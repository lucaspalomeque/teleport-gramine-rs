# CLAUDE.md

This file orients AI assistants working in the `teleport-gramine-rs` repository. Read this before making changes.

## What this project is

Teleport is the TEE-resident backend for "post-once" Twitter (X) account links. A user authorizes a one-shot post under an LLM-enforced policy, the backend mints an NFT representing that authorization on Base, and when the NFT is redeemed on-chain (with content matching the policy), the backend posts the tweet exactly once.

The whole backend runs inside an Intel SGX enclave under [Gramine](https://gramine.readthedocs.io/). The point of the TEE is auditability: the program inside the enclave is the only thing that can sign tweets, and outside observers can verify the enclave's measurement (`mrenclave`) matches the published source.

The frontend (at `teleport.best`) is **not** in scope and **not trusted** — only `tee.teleport.best` is the TEE endpoint. See `AUDITING.md` for the threat model.

> Note from `README.md`: "This is the last time we write anything in Gramine-SGX. Onward to TDX!" — i.e. the project is in maintenance mode for this stack.

## Code map

```
src/
├── main.rs              # Boot sequence: privkey + CSR, await cert, derive shared key,
│                        # SGX-attest, start Axum server + NFT event loop
├── lib.rs               # Re-exports `twitter` for use by bin/ targets
├── endpoints.rs         # Axum HTTP handlers + `SharedState`
├── cert.rs              # CSR generation (OpenSSL) for Let's Encrypt
├── sgx_attest.rs        # Writes user_report_data to /dev/attestation/* and reads quote
├── oai.rs               # `is_tweet_safe` — calls gpt-4o to enforce policy
├── templates/mod.rs     # Askama templating (renders templates/modal.html)
├── actions/
│   ├── nft.rs           # alloy bindings via sol!() against abi/nft.json;
│   │                    # subscribe_to_nft_events, mint_nft, redeem_nft, NFTAction queue
│   └── wallet.rs        # WalletProvider type + http provider builder
├── db/
│   ├── mod.rs           # `TeleportDB` trait + DTOs (User, NFT, PendingNFT, Session)
│   ├── in_memory.rs     # InMemoryDB — backs users with one JSON file per address
│   │                    # under shared/users/<address>.user
│   └── client_db.rs     # Async tokio-postgres client for the public NftIndex/RedeemedIndex tables
├── twitter/
│   ├── mod.rs           # module exports + get_callback_url
│   ├── auth.rs          # OAuth1 request_token / authorize_token (twitter v1)
│   ├── builder.rs       # TwitterBuilder + TwitterClient (reqwest_oauth1 wrapper)
│   ├── info.rs          # GET /2/users/me
│   ├── post.rs          # POST /2/tweets, multipart media upload
│   ├── react.rs         # POST /2/users/{id}/likes and /retweets
│   └── tweet.rs         # Tweet body builder
└── bin/
    ├── redeem.rs        # one-off binary: batch-redeem NFT range using abi/redeem.json
    ├── chaos.rs         # parallel multi-account tweet test using tokens.json
    └── user_info.rs     # parallel users/me lookup → user_infos.json

abi/                     # Sol JSON ABIs (nft.json, redeem.json)
templates/modal.html     # The Approval Window the user MUST click; rendered by PolicyTemplate
scripts/                 # Python helpers: cert fetch (crt.sh), Selenium login, mint, csv→json
auditing/                # Snapshots of past releases (snapshot-003 ... v008)
exex.manifest.template   # Gramine manifest (encrypted /root/save and /root/shared mounts)
exex.sgx                 # Built signed enclave (committed binary)
Dockerfile               # Reproducible build under gramineproject/gramine:1.7-jammy
docker-compose.yml       # Wires SGX devices + aesm.socket; loads private.env
fly.toml                 # Currently configured to run port 3000 (non-HTTPS path)
app.py / pyproject.toml  # Tiny Flask helper used during local dev for the redirect dance
```

## Architecture in one paragraph

`main.rs` runs a startup choreography: (1) generate or load a sealed RSA keypair under `/root/save/private_key.pem`, write a CSR to `untrustedhost/request.csr`; (2) wait for the host to drop a Let's-Encrypt-issued cert at `untrustedhost/certificate.pem`; (3) either generate a fresh shared key (`BOOTSTRAP=1`), receive one over a one-shot HTTPS server on port 8001, or — if `ONBOARD=1` — push it to a peer enclave; (4) HKDF-derive a Gramine seal key and an Ethereum wallet key from the shared secret; (5) write an SGX attestation quote binding the cert pubkey and signer address to `untrustedhost/quote.dat`; (6) start the Axum HTTPS server (port 8001) plus a tokio task that subscribes to NFT events on Base via WS and a `nft_action_consumer` that serializes mint/redeem transactions through an mpsc channel.

## HTTP endpoints (`src/endpoints.rs`)

| Method | Path           | Purpose |
| ------ | -------------- | ------- |
| GET    | `/new`         | OAuth1 step 1: get request_token, redirect to Twitter |
| GET    | `/callback`    | OAuth1 step 2: exchange verifier, set `teleport_session_id` cookie, redirect to frontend with sig |
| GET    | `/approve`     | Render `modal.html` Approval Window (gates `/mint`) |
| POST   | `/mint`        | Mint NFT — **requires `Referer` to start with `https://{tee_url}/approve`** |
| POST   | `/redeem`      | Submit redeem transaction on chain |
| POST   | `/checkRedeem` | Run `oai::is_tweet_safe` against content + policy |
| GET    | `/tweetId`     | Look up the tweet id stored after a redemption (also writes back to Postgres) |
| GET    | `/cookietest`  | Test cookie set |
| GET    | `/`            | "Hello, World!" |

The `Referer` check on `/mint` is the security-critical chokepoint described in `AUDITING.md` — do not loosen it without re-reading the threat model.

## Build / run

This codebase only meaningfully runs inside Gramine. Do **not** assume you can just `cargo run` and exercise the full system.

| Task | Command |
| ---- | ------- |
| Compile (release) | `cargo build --release` |
| Format | `cargo fmt` (uses `rustfmt.toml` — `imports_granularity = "Crate"`, `use_small_heuristics = "Max"`, no trailing semicolons) |
| Tests (mostly hit the network) | `cargo test` (requires env vars, see below) |
| Build manifest only | `make` |
| Build + sign for SGX | `make SGX=1` |
| Run under Gramine (direct, no SGX) | `make start-gramine-server` (no SGX env) |
| Run under SGX | `SGX=1 make start-gramine-server` |
| Reproducible enclave build | `docker build -t teleport . && docker run --rm -it teleport` (prints `mrenclave`) |
| Full SGX run | `docker compose up` (needs `/dev/sgx_enclave`, `/dev/sgx_provision`, `aesm.socket`) |

The `Makefile` reads `private.env` before `gramine-direct` / `gramine-sgx` exec — that file is gitignored. Use `private.env.example` as a template; `teleport.env` holds the public RPC/contract addresses and is mounted as a trusted file inside the manifest.

Toolchain: `rust-toolchain` pins **`nightly-2024-06-01`**. The Dockerfile installs `1.75.0` for the build container. Cargo edition is 2021. Default feature set is `https`; build with `--no-default-features` to bind plain HTTP on 3000 (used by `fly.toml`).

## Things to know before editing

- **Persistence is split across three places.** Per-user data lives in plaintext JSON files under `shared/users/{address}.user` (written by `InMemoryDB::add_user`). Other state (sessions, oauths, tweets, pending NFTs) is in-process only — restart loses it. Public-facing state (`NftIndex`, `RedeemedIndex`, `User.haveBeenRedeemed`) is in Postgres via `client_db.rs`. The Postgres schema uses quoted PascalCase column names (Prisma-style).
- **`/root/save` and `/root/shared` are encrypted Gramine mounts.** `/root/save` is sealed to the enclave measurement (`_sgx_mrenclave`); `/root/shared` uses the HKDF-derived `shared` key so peer enclaves can read it. Do not write secrets anywhere else.
- **Don't change the manifest casually.** Any change to `exex.manifest.template`, the trusted file list, or any included system library changes `mrenclave`, which invalidates the published measurement and breaks auditability. The CI workflow (`.github/workflows/sgx-attestation.yml`) regenerates the sigstruct on every push and rewrites the README.
- **Cargo.lock is gitignored** (per `.gitignore`) but a copy lives at the repo root for the Docker dependency-cache trick. Don't blindly delete it.
- **`bin/redeem.rs` is excluded from the Docker build** (`RUN rm src/bin/redeem.rs`) because it depends on `abi/redeem.json`, which is gitignored. If you touch `bin/redeem.rs`, expect it to compile locally only.
- **NFT actions are funneled through `mpsc::channel(100)` in `main.rs`** so all on-chain writes go through a single signer with a sequential nonce. Don't bypass `nft_action_sender` and call `mint_nft` / `redeem_nft` directly from a handler.
- **`subscribe_to_nft_events`** decodes `NewTokenData`, `RedeemTweet`, and `Transfer`. `RedeemTweet` is the only place actual tweets are sent — the LLM check (`is_tweet_safe`) runs there, and a failed safety check silently drops the tweet (`Ok(())` is returned). Be deliberate before changing that flow.
- **OAuth is OAuth 1.0a** (Twitter v1 endpoints for auth, v2 endpoints for tweet/userinfo). Don't refactor it to OAuth2 without thinking about the consumer-key/secret model passed via Gramine `passthrough` env vars.

## Conventions

- Errors use `eyre::Result` everywhere. `unwrap()`/`expect()` is heavily used in startup paths and handlers — follow the local style; do not introduce a new error type.
- Logging is `log` + `env_logger`. Default `RUST_LOG=info` is set in the manifest.
- `serde_with::skip_serializing_none` is used for tweet bodies — keep optional fields `Option<T>`.
- Format with the project `rustfmt.toml` before committing. Notably: no trailing semicolons, vertical trailing commas, max-width "small heuristics".
- Tests that need credentials read them from `dotenv::dotenv().ok()` + env vars (`OPENAI_API_KEY`, `NFT_MINTER_MNEMONIC`, `RPC_URL`, `RPC_KEY`, `TEST_ACCESS_TOKEN`, `TEST_ACCESS_SECRET`). Many tests are commented out for that reason — don't uncomment them in CI without thought.
- This is **not production code** (per the README). Don't add audit-grade hardening unless asked; do preserve the existing security invariants.

## Working in this repo as Claude

- Active development branch for this repo is `claude/add-claude-documentation-wLyrt` — commit and push there.
- Never modify `exex.sgx`, `exex.sig`, or `Cargo.lock` by hand. Let the CI workflow regenerate the SGX sigstruct.
- If a change affects what's in the enclave (any source change, any system lib version, any trusted-file list change), call out that the `mrenclave` and the README's published measurement will change.
- The frontend repo and contract source are out of scope here. NFT contract is at `0xAA875A983746F2A5e9F7ECcDC1BC988Ca7cE4035` on Base.
- Skim `AUDITING.md` before changing anything in the cert/quote/approval-window flow.
