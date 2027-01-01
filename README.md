# `logfmt_kv` — Pure Blood Zero-Alloc `logfmt` Parser & Encoder

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/logfmt-kv/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/logfmt-kv/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/logfmt-kv@v0.1.0 --name logfmt_kv`
> **Docs & Benchmarks:** [blood-libs.github.io/logfmt-kv/](https://blood-libs.github.io/logfmt-kv/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Parsers, Queries & Languages

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.270 ms | 1.304 ms | **Blood 4.82× faster** |
| WASM32 `Oz` gz | 7.1 KiB | 7.7 KiB | -9% |
| Native ELF / RSS | 152.8 KiB / 1864 KiB | 301.4 KiB / 2264 KiB | -49% ELF |
| LLVM Tests | 46/46 passed (0.92s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, sans-I/O, zero-allocation **`logfmt`** structured log parser, SIMD streaming
scanner, typed record model, and smart auto-quoting serializer in pure **Blood `v0.0.26`**,
covering Heroku / Go (`kr/logfmt`, `go-logfmt`) / Grafana Loki `logfmt` with full parity
against Rust [`logfmt 0.0.2`](https://crates.io/crates/logfmt/0.0.2).

## Capabilities & Scope

- **Zero-Allocation SIMD Streaming (`stream.blood`, `@budget(max_heap_allocs: 0)`):**
  - `LogfmtLineIter` (`\n` and `\r\n` splitting matching Rust `str::lines()`) and
    `LogfmtPairIter` (`@derive(Copy)`) yield `(key: Span, value: Option<ValueView>)`
    directly over `[u8]` using SIMD `std.bytes.find_byte`, `std.bytes.find_byte2`, and
    zero-false-positive `std.bytes.find_stop_nibble` tables.
  - `UnescapeIter` / `next_unescaped_segment`, `unescape_value_into`, and
    `ValueView.eq_bytes` decode and compare escaped quoted strings (`\"`, `\\`, `\n`,
    `\r`, `\t`, `\uXXXX`) with **0 heap allocations** (fast-pathing plain/unquoted
    values directly with zero extra passes).
  - `scan_logfmt_summary`, `scan_logfmt_summary_strict`, `fold_logfmt_stream`, and
    `fold_logfmt_stream_strict` process entire multi-line log streams in one pass with
    **0 heap allocations**.
- **Three Parsing Modes (`error.blood`):**
  - `ParseMode.Lenient`: standard `kr/logfmt` / `go-logfmt` / Grafana Loki lenient
    parsing (handles `k=` and `k=""` anywhere on the line, skips leading `=garbage`
    tokens, recovers unclosed quotes at EOL, preserves unknown `\x` escapes literally).
  - `ParseMode.Strict`: strict validation returning `LogfmtError { kind, offset, line, col }`
    on empty keys, control chars or `"` in keys, unexpected `"`/`=` in unquoted values,
    unterminated quotes, unknown/truncated escapes, and invalid UTF-8.
  - `ParseMode.Compat` (`parse_compat` / `LogfmtPairIter.with_mode(buf, .Compat)`):
    reproduces Rust `logfmt 0.0.2`'s exact character state machine.
- **Owned DOM & Typed Accessors (`types.blood`, `parser.blood`):**
  - `parse`, `parse_compat`, `parse_line`, `parse_line_str`, `parse_line_strict`,
    `parse_lines`, `parse_lines_strict`.
  - `LogRecord` with `get` (last-write-wins), `get_first`, `get_all`, `get_pair`,
    `contains`, `is_flag`, `get_i64`, `get_u64`, `get_f64`, and `get_bool` (treating
    bare flags as `true`).
- **Smart Auto-Quoting Writers (`writer.blood`):**
  - `LogfmtWriter` (`std.bytes.Bytes`) and `@derive(Copy)` zero-allocation
    `SliceLogfmtWriter` (`mut [u8]`, atomic rollback on `BufferTooSmall`).
  - Automatically quotes and escapes empty values (`""`) and values containing
    whitespace, `=`, `"`, `\`, or ASCII control bytes; leaves clean tokens unquoted.
  - Typed methods: `write_str`, `write_bytes`, `write_i64`, `write_u64`, `write_f64`
    (exact shortest round-trip IEEE-754 decimal, 0 heap allocs across all bit patterns),
    `write_bool`, `write_flag`, `write_empty`, `write_record`, `finish_line`.

## Design Highlights

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, **0 external
  dependencies** (`std` only) — compiles identically on native LLVM, BIR VM, and
  freestanding `wasm32-unknown-unknown` (`0` host imports).
- **Proven zero-allocation hot paths:** `LogfmtLineIter`, `LogfmtPairIter` (lenient,
  strict, compat), `UnescapeIter` / `next_unescaped_segment`, `unescape_value_into`,
  `ValueView.eq_bytes`, `scan_logfmt_summary`, `fold_logfmt_stream`, and every method
  of `SliceLogfmtWriter` (including extreme subnormal `f64` values) pass
  `@budget(max_heap_allocs: 0)` verification in the Blood BIR VM.
- **Property-tested & fuzz-hardened:** 46 tests across `parser_tests.blood`,
  `writer_tests.blood`, and `stream_property_tests.blood` covering the full upstream
  `logfmt 0.0.2` suite, `go-logfmt`/Loki/Heroku/slog edge cases, strict diagnostics,
  `std.Tape` round-trip & differential proofs, and arbitrary-byte zero-trap fuzzing.

## Installation

Add `logfmt_kv` to your `package.blood`:

```blood
Package {
    name: "my_logger"
    src: "."
    deps: [
        Dep { name: "logfmt_kv", git: "https://github.com/Blood-Libs/logfmt-kv", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Parse & Typed Lookups

```blood
let line: str = "level=info svc=api-gw status=200 latency_ms=14.25 retryable msg=\"request \\\"ok\\\"\" err=\"\""
let rec: logfmt_kv.LogRecord = logfmt_kv.parse_line_strict_str(line)?

assert rec.get("level") == .Some("info")
assert rec.get_u64("status")? == .Some(200u64)
assert rec.get_f64("latency_ms")? == .Some(14.25)
assert rec.get_bool("retryable")? == .Some(true)
assert rec.get("msg") == .Some("request \"ok\"")
assert rec.get("err") == .Some("")
```

### Zero-Allocation Streaming (`@budget(max_heap_allocs: 0)`)

```blood
let sum: logfmt_kv.LogfmtSummary = logfmt_kv.scan_logfmt_summary_strict(log_bytes)?
assert sum.lines >= 1u64

let lines: logfmt_kv.LogfmtLineIter = logfmt_kv.LogfmtLineIter.new(log_bytes)
loop {
    let .Some(lv) = lines.next_non_empty(log_bytes) else { break }
    let pit: logfmt_kv.LogfmtPairIter = lv.pairs(.Strict)
    loop {
        let .Some(pv) = pit.next_strict(log_bytes)? else { break }
        let _ = pv.key_bytes(log_bytes)
    }
}
```

### Smart Auto-Quoting Writer (Owned & Zero-Alloc Slice)

```blood
let w: logfmt_kv.LogfmtWriter = logfmt_kv.LogfmtWriter.new()
w.write_str("level", "warn")
w.write_u64("status", 429u64)
w.write_f64("latency_ms", 83.71)
w.write_str("msg", "rate \"limit\" exceeded")
w.write_flag("retryable")
w.finish_line()

// Zero-allocation encoding directly into a stack slice:
let dst: [u8; 256] = [0u8; 256]
let sw: logfmt_kv.SliceLogfmtWriter = logfmt_kv.SliceLogfmtWriter.new()
sw.write_str(mut dst, "level", "info")?
sw.write_i64(mut dst, "delta", -42i64)?
sw.finish_line(mut dst)?
```

## Parity & Coverage vs Upstream `logfmt 0.0.2` & `go-logfmt`

| Capability | Rust `logfmt 0.0.2` | `go-logfmt` / Loki | `logfmt_kv` `v0.1.0` |
|---|---|---|---|
| Key/value pairs (`k=v`) & bare boolean flags (`flag`) | Yes | Yes | Yes |
| Empty values (`k=` and `k=""`) at EOL | Yes | Yes | Yes |
| Empty values (`k=` and `k=""`) mid-line | Drops key | Yes | Yes (`Lenient`/`Strict`) + `Compat` for `0.0.2` quirk |
| Quoted strings with `\"`, `\\`, `\n`, `\r`, `\t`, `\uXXXX` | `\"` & `\\` only | Yes | Yes (`Standard`) + `Compat` mode |
| UTF-8 keys and values (e.g. `ƒ=2h3s`, emoji) | Yes | Yes | Yes |
| Strict validation with offset/line/col errors | No | Yes | Yes (`ParseMode.Strict`) |
| Multi-line streaming (`LF`/`CRLF`) with 0 heap allocs | No (`Vec<Pair>`) | Allocates decoder | Yes (`LogfmtLineIter`, `LogfmtPairIter`, `fold_logfmt_stream`) |
| Typed accessors (`i64`, `u64`, `f64`, `bool`, `get_all`) | No | No | Yes (`LogRecord`) |
| Smart auto-quoting serializer (owned + zero-alloc slice) | No | Encoder | Yes (`LogfmtWriter` + `SliceLogfmtWriter`) |

## Known Limitations

- `logfmt_kv` is **sans-I/O** (`caps: []`, `0 unsafe`): reading log files or writing
  to sockets/stdout is delegated to the caller's host layer.
- `\uXXXX` decoding in `Standard`/`Strict` mode supports all non-surrogate BMP scalars
  (`U+0000`..`U+D7FF`, `U+E000`..`U+FFFF`); astral characters are written and parsed
  directly as raw UTF-8 bytes without escaping.
- `LogRecord.get` performs linear reverse scan over `pairs` (ideal for typical 5–40
  field log lines); callers indexing thousands of fields per line can stream directly
  with `LogfmtPairIter` or index into `std.SecureMap`.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `logfmt` 0.0.2 using identical fixtures, identical FNV-1a 64-bit output checksums (`6941770392494065743`), ABBA interleaving, and `5×` liveness gates. Full harness and all 260 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 256-logfmt-kv Benchmark Workload (Multi-Line `logfmt` Structured Log Stream Parsing & Unescaping)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.270 ms/call | 1.304 ms/call | **Blood 4.82× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1864 KiB | 2264 KiB | -18% |
| **Native ELF binary** (stripped release) | 152.8 KiB | 301.4 KiB | -49% |
| **Release build time** (cold) | 2.2s | 2.8s | 1.3× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.391 ms/call | 1.683 ms/call | **Blood 4.30× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 16.1 KiB / **6.5 KiB** | 19.9 KiB / 8.2 KiB | -21% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 15.6 KiB / **7.1 KiB** | 17.1 KiB / 7.7 KiB | -9% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=46 executed=46 passed=46 failed=0 skipped=0 refused=0` (0.92s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 4.82× faster natively** (`0.270 ms` vs `1.304 ms`) and **Blood is 4.30× faster in WASM32** (-9% `Oz` gz), with `0 unsafe`, `caps: []`, -49% native ELF, and -18% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## Credits & License

- Licensed under the **MIT License** (see [`LICENSE`](LICENSE)).
- Upstream attribution and specification notes are documented in [`NOTICE.md`](NOTICE.md).
