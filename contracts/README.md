# ChenAIKit Soroban Contracts

This workspace contains the Soroban smart contracts and shared contract utilities for ChenAIKit.

## Crate Inventory & Authorization Rules

| Crate | Public Entry Points | Authorization Rules | Key Failure & State Coverage |
| --- | --- | --- | --- |
| `credit-score` | `initialize`, `set_scorer`, `record_score`, `update_score`, `clear_score`, `get_score`, `get_admin`, `get_scorer`, `validate_score` | `initialize`: one-time `admin.require_auth()`; `set_scorer` / `clear_score`: admin only; `record_score` / `update_score`: scorer only; reads & `validate_score`: public | Uninitialized calls, duplicate init, unauthorized role cross-calls, score > `MAX_SCORE` (1000), duplicate subject score, missing subject update/clear, explicit `env.auths()` assertions |
| `fraud-detect` | Initialization, scoring, indicator/pattern management, configuration, and upgrade entry points | Admin / authorized operator checks per contract module | Zero/max boundary values, malformed inputs, state rejection, concurrency simulation, scoring & indicator bounds, event validation, upgrade boundary checks |
| `governance` | `init`, `add_voter`, `create_proposal`, `vote`, `finalize` | `init`: one-time `admin.require_auth()`; `add_voter`: admin only; `create_proposal`: proposer auth; `vote`: registered voter auth; `finalize`: caller auth after `end_time` | Duplicate init, non-admin `add_voter`, empty description, past/equal `end_time`, unregistered voter, duplicate vote, voting after close, early finalize, duplicate finalize, persisted tally/finalized checks, `env.auths()` assertions |
| `oracle-network` | `initialize`, `stale_threshold_secs`, `register_source`, `submit_reading`, `get_reading`, `aggregate` | `initialize`: one-time `admin.require_auth()`; `register_source`: admin only; `submit_reading`: registered source auth; reads & `aggregate`: public | Uninitialized registration, duplicate init, unauthorized & duplicate source registration, unregistered source submission, stale readings (> 300s), insufficient quorum (< 2 fresh sources), single-source resubmission, median conflict/outlier rejection, zero-median boundary, `env.auths()` assertions |
| `model-attestation` | `ping`, `provenance_format_version`, `provenance_fields`, `initialize`, `create_attestation`, `update_attestation`, `invalidate_attestation`, `get_attestation` | `initialize`: one-time `admin.require_auth()`; `create_attestation` / `update_attestation` / `invalidate_attestation`: admin only; reads & provenance metadata: public | Uninitialized calls, duplicate init, unauthorized callers, duplicate record creation, missing record mutations, stale `expected_version`, terminal `Invalidated` immutability, provenance schema sync, `env.auths()` assertions |
| `common-utils` | `ErrorCategory` (`Authorization`, `Validation`, `Dependency`, `Internal`, `NotFound`) | Pure `rlib` (no contract entry points) | Frozen `u32` code serialization, Soroban `Error` round-trip decoding, category distinctness |

## Running Tests & CI Checks Locally

Run all commands from the `contracts/` directory:

```bash
# 1. Verify formatting
cargo fmt --all --check

# 2. Run Clippy with warnings denied (matches Contracts CI)
cargo clippy --workspace --all-targets -- -D warnings

# 3. Run the full unit and integration test suite
cargo test --workspace

# 4. Build release WASM artifacts
cargo build --workspace --release --target wasm32-unknown-unknown
```

To run tests for a single crate with output visible:

```bash
cargo test -p credit-score -- --nocapture
cargo test -p governance -- --nocapture
cargo test -p oracle-network -- --nocapture
cargo test -p model-attestation -- --nocapture
cargo test -p fraud-detect -- --nocapture
cargo test -p common-utils -- --nocapture
```

## Interpreting Failures

- **Authorization test failures (`Unauthorized`, unexpected panic, or `env.auths()` mismatch):** Check that the expected principal (`admin`, `scorer`, `source`, `voter`, or `proposer`) is checked against stored roles and invokes `require_auth()` before mutating storage.
- **Validation / boundary failures (`InvalidScore`, `StaleData`, `ConflictingSources`, `StaleVersion`, or panic messages):** Verify boundary conditions (inclusive vs. exclusive bounds such as `value > MAX_SCORE`, `age > STALE_THRESHOLD_SECS`, `end_time <= start_time`, `current_time >= proposal.end_time`) and confirm rejected calls do not write to persistent or instance storage.
- **Clippy or formatting failures:** Run `cargo fmt --all` to fix formatting and address all `cargo clippy --workspace --all-targets -- -D warnings` diagnostics before pushing (`RUSTFLAGS="-D warnings"` is enforced in `.github/workflows/contracts.yml`).
- **WASM build failures:** Ensure the target is installed (`rustup target add wasm32-unknown-unknown`) and that no `std`-only types are used outside `#[cfg(test)]`.
