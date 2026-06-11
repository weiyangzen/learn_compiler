# Research: sources/mold/third-party/rust-demangle/test-harness/examples/check-csv-dataset.rs

Source group: `group-007393-4caf029903d1`
Grouped report: `Docs/researches/groups/group-007393-4caf029903d1_research.md`

## `sources/mold/third-party/rust-demangle/test-harness/examples/check-csv-dataset.rs`
Purpose: auxiliary example that reads CSV datasets of mangled symbols and runs demangling for v0-related columns in both verbose and non-verbose modes.

Important symbols/configuration: expects the exact CSV header `legacy+generics,legacy,mw,mw+compression,v0,v0+compression`; for each row it skips the first four columns and validates the rest by formatting demangled output.

Dependencies/integration: uses `rust_demangle_c_test_harness::demangle`.

Risks/study notes: this is an example, not an automated test; it unwraps file and line parsing aggressively, so malformed datasets abort immediately.
