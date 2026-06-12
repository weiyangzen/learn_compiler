# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/integrated_benchmarks.rs

## Purpose

`integrated_benchmarks.rs` contains slow, fully integrated performance tests for rust-analyzer. The benchmarks load a real Cargo workspace, mutate real files in an `AnalysisHost`, and exercise highlighting, completion, and diagnostics to debug performance regressions with profiling instrumentation.

## Important APIs and Data Structures

- `file_id` maps a `VfsPath` to a non-excluded `vfs::FileId` and panics if the target is missing.
- `integrated_highlighting_benchmark`, `integrated_completion_benchmark`, and `integrated_diagnostics_benchmark` are `#[test]` functions gated by the `RUN_SLOW_BENCHES` environment variable.
- `patch` replaces the first matching text fragment and returns the edit start index for position construction.
- `completion_config` builds a full `CompletionConfig` with imports, snippets, term search, insert-use settings, and empty resolve fields.
- Key data structures include `CargoConfig`, `LoadCargoConfig`, `AnalysisHost`, `ChangeWithProcMacros`, `DiagnosticsConfig`, `CompletionConfig`, `FilePosition`, `TextSize`, and `InsertUseConfig`.

## Control Flow

Each benchmark returns immediately unless `RUN_SLOW_BENCHES` is set. It then uses `test_utils::project_root()` to load rust-analyzer's own workspace through `load_workspace_at`, with sysroot discovery, all targets, build-script output loading, and a sysroot proc-macro server. The resulting database is wrapped in `AnalysisHost`, and the target file is located through the loaded VFS.

The highlighting benchmark warms highlighting, mutates `config.rs`, applies the change to the host, initializes hierarchical profiling, and reruns `highlight_as_html`. The completion benchmark loads `hir/src/lib.rs`, injects synthetic completion contexts before `db.struct_signature(self.id)`, warms one completion query, then profiles unqualified-path and dot completions after incremental edits. The diagnostics benchmark builds a `DiagnosticsConfig`, warms full diagnostics, mutates the file, and profiles `full_diagnostics`.

## Dependencies

The file depends on `load_cargo` workspace loading, `project_model::CargoConfig`, `test_utils::project_root`, `vfs`, `hir::ChangeWithProcMacros`, `ide` analysis/config types, `ide_db` snippet/import settings, `profile::cpu_span`, `stdx::timeit`, and `crate::tracing::hprof`.

## Integration Points

These tests sit inside the rust-analyzer crate under `#[cfg(test)]` from `lib.rs`. They intentionally cross crate boundaries: Cargo/project loading, VFS path resolution, Salsa-backed analysis databases, proc-macro setup, incremental change application, completion, diagnostics, highlighting, and profiling output all run together.

## Risks

The benchmarks depend on exact source snippets in rust-analyzer's own repository; if those snippets move or change, `patch` will panic. They are environment-gated and not normal CI performance tests, so regressions can go unnoticed unless explicitly run. Workspace loading and proc-macro behavior can make timings noisy. The tests panic on missing or excluded files and use real workspace structure, so they are sensitive to repository layout changes.

## Test and Build Signals

Normal `cargo test` should compile these tests but skip their bodies unless `RUN_SLOW_BENCHES` is set. With `RUN_SLOW_BENCHES=1`, useful signals are successful workspace loading, successful snippet patching, no panics in analysis queries, printed `stdx::timeit` timings, and hprof/cpu-span output around the profiled operations.
