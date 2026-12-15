# RECEIPT: how `auto_reauth-1.0.0.hmod` was built

**Package:** `auto_reauth-1.0.0.hmod`, 12,893 bytes,
SHA-256 `6d4df26fe3b9332b3385939514203d3229f29c0f4cb7b8c953dc34668736afed`, unsigned,
pinned to Horizon `f00125f61f794aaa3d4e950d301f353b35b6ee3d`, mixins `e59da9094f0c2fdda6c627fe9eff22dec6a906f0`,
mod API 0.2, game 26.3.

**Source revision:** `main` at `4fc3e752efb035ed0f1f372af20477865ad279fe`. Every file the package carries is byte-identical to this tree
(`src/lib.rs`, `src/runtime.rs`, `Cargo.toml`, `horizon-mod.toml`, `LICENSE`, `README.md` verified after the build).

**Toolchain:** rustc/cargo 1.99.1 (58cf8f9c3 2026-10-13), the SDK's pinned toolchain; the SDK staged
into `.horizon/sdk/api` at the pinned revision.

**Commands and result**

```text
cargo build -j 1   # BUILD_EXIT=0
cargo test  -j 1   # TEST_EXIT=0, 11 passed; 0 failed
```

Tests green on the packaged tree:

```text
runtime::tests::authorize_url_carries_the_client_and_state
runtime::tests::callback_queries_parse
runtime::tests::command_grammar
runtime::tests::config_round_trips_and_defaults
runtime::tests::expiry_reads_a_jwt
runtime::tests::form_encoding_round_trips
runtime::tests::profile_parsing_dash_and_name
runtime::tests::status_mapping_and_lines
runtime::tests::token_bodies_ask_for_the_right_grants
runtime::tests::token_parsing_keeps_the_old_refresh_token
runtime::tests::xbox_chain_bodies_and_answers
```

**Contents of the package** (SHA-256 of every file inside the archive):

| file | bytes | sha256 |
| --- | --- | --- |
| `Cargo.toml` | 340 | `3b721e2d6496ac04d72fe82a93eb73ace0532b9a431d939e8a336b1be9b258af` |
| `LICENSE` | 1122 | `6c05312e2b29bcf24ac915395e0c97b5bfde84828ad1e337be5410a108b4d44e` |
| `README.md` | 1749 | `543f6dd0ce0d27afd8b8863166f742c3a87866eb219d0849b7716a9c0b310c79` |
| `horizon-mod.toml` | 1542 | `8d1a75202987738b10e3f255472f8d970591b20494a4629a9a9fac3dd9aec574` |
| `src/lib.rs` | 2966 | `24701484b1831102f685e34b9d92694fed876b65b374524837eca6be54ade927` |
| `src/runtime.rs` | 29573 | `1e8817d5f8dd49652b6ae129190b8294f14554140a0b7441ee7a3cbe5569cc78` |
