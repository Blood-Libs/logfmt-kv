# Changelog

All notable changes to `logfmt_kv` (`Blood-Libs/logfmt-kv`) are documented here.

## [0.1.0] - 2026-12-31

### Added
- **Spans, Parse Modes & Structured Errors (`error.blood`):** `@derive(Copy, Eq, Show)`
  `Span`, `ParseMode` (`Lenient`, `Strict`, `Compat`), `LogfmtErrorKind` (`EmptyKey`,
  `InvalidKeyChar`, `UnexpectedQuote`, `UnexpectedEquals`, `InvalidValueChar`,
  `UnterminatedQuote`, `InvalidEscape`, `InvalidUtf8`, `InvalidNumber`, `InvalidBool`,
  `BufferTooSmall`), and `LogfmtError` with exact 0-based byte offset and 1-based line/column.
- **Zero-Allocation SIMD Streaming Engine (`stream.blood`):** `@derive(Copy)`
  `LogfmtLineIter`, `LogfmtPairIter`, `LineView`, `PairView`, `ValueView`,
  `UnescapeIter` / `next_unescaped_segment`, `unescape_value_into`,
  `unescape_value_into_compat`, `ValueView.eq_bytes`, `LogfmtSummary`,
  `scan_logfmt_summary`, `scan_logfmt_summary_strict`, `fold_logfmt_stream`,
  `fold_logfmt_stream_strict`, and `fold_logfmt_stream_strict_counts` — using SIMD
  `std.bytes.find_byte`, `std.bytes.find_byte2`, `std.bytes.find_stop_nibble`, and
  `std.bytes.is_valid_utf8`, all proven under `@budget(max_heap_allocs: 0)`.
- **Owned DOM & Typed Accessors (`types.blood`, `parser.blood`):** `LogPair`,
  `LogRecord` with `get`, `get_pair`, `get_first`, `get_all`, `get_i64`, `get_u64`,
  `get_f64`, `get_bool`, `contains`, `is_flag`, plus `parse`, `parse_compat`,
  `parse_line`, `parse_line_str`, `parse_line_strict`, `parse_line_strict_str`,
  `parse_lines`, and `parse_lines_strict`.
- **Smart Auto-Quoting Serializers (`writer.blood`):** `is_valid_key`,
  `needs_quoting`, `LogfmtWriter` (`std.bytes.Bytes`), and `@derive(Copy)`
  `SliceLogfmtWriter` (`mut [u8]`, proven under `@budget(max_heap_allocs: 0)` for all
  types including shortest round-trip IEEE-754 `f64` formatting and atomic rollback on
  `BufferTooSmall`).
- **Verification Suite (`parser_tests.blood`, `writer_tests.blood`, `stream_property_tests.blood`):**
  46 tests covering every case of upstream `logfmt 0.0.2`, `kr/logfmt`, `go-logfmt`,
  Loki/Heroku/slog logs, strict error diagnostics, writer round-trips, 6
  `@budget(max_heap_allocs: 0)` proofs, `std.Tape` property/differential tests, and
  arbitrary-byte zero-trap fuzzing.
