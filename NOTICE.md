# NOTICE

`logfmt_kv` (`Blood-Libs/logfmt-kv`) is an independent, clean-room pure Blood
implementation of the Heroku / Go / Grafana Loki `logfmt` structured log parser,
zero-allocation SIMD streaming engine, typed record model, and canonical
auto-quoting encoder.

## Upstream Reference Studied

- **Crate:** `logfmt` `0.0.2` on crates.io (455K+ downloads, zero runtime dependencies)
  - **Crates.io tarball:** `https://static.crates.io/crates/logfmt/logfmt-0.0.2.crate`
  - **Tarball SHA-256:** `879777f0cc6f3646a044de60e4ab98c75617e3f9580f7a2032e6ad7ea0cd3054`
  - **VCS Git SHA-1 (`.cargo_vcs_info.json`):** `ead34a7b07df3cd9fc356c2a63b370d2bdce82d2`
  - **Original Author / Copyright:** Copyright (c) 2018 Brandur (`brandur@mutelight.org`)
  - **Original License:** MIT License (`LICENSE` in `logfmt-0.0.2.crate`)
  - **Repository note:** `Cargo.toml` in `logfmt-0.0.2.crate` omits a `repository` field; `README.md` notes it was forked from the Rust `logfmt` parser to publish the crate.

## Specifications & Ecosystem Conventions Referenced

- **Heroku `logfmt` / `kr/logfmt` (Keith Rarick, MIT):** key/value and bare boolean flag syntax, space/tab separation, unquoted tokens, and quoted values.
- **`go-logfmt/logfmt` (Chris Hines, MIT) & Go `log/slog`:** strict key/value character classes, empty values (`k=` and `k=""`), escape sequences (`\"`, `\\`, `\n`, `\r`, `\t`, `\uXXXX`), and minimal smart auto-quoting on serialization.
- **Grafana Loki `logfmt` stage:** multi-line log stream processing, UTF-8 keys and values, last-write-wins field lookup, and lenient recovery on malformed log lines.

This repository contains no code copied verbatim from any upstream Rust or Go
package; all Blood source files are original implementations written in Blood
`v0.0.26` and licensed under the MIT License (see `LICENSE`).
