# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/cli/analysis_stats.rs

## Purpose
This file implements the `analysis-stats` command, a comprehensive batch analyzer for loading a project, collecting HIR/item statistics, running lowering/type/MIR/const-eval/data-layout workloads, optionally exercising IDE features and term search, and reporting timings, metrics, and memory.

## Important APIs/Data Structures
`flags::AnalysisStats::run` is the main entrypoint. Helper phases include `run_lang_items`, `run_body_lowering`, `run_inference`, `run_mir_lowering`, `run_data_layout`, `run_const_eval`, `run_ide_things`, and `run_term_search`. Data helpers include `PrettyItemStats`, `UsizeWithUnderscore`, `location_csv_expr`, `location_csv_pat`, syntax-range helpers, `shuffle`, and `percentage`.

## Control Flow
The command builds a `CargoConfig`, discovers a manifest, loads metadata and optional build-script outputs, then loads the workspace database. It collects source-root LOC and item-tree statistics, walks crates/modules to gather bodies, signatures, variants, ADTs, files, and declaration counts, optionally shuffles work, and executes selected analysis phases unless skip flags are set. After optional IDE and term-search passes, it triggers LRU eviction and type garbage collection, reports total time/memory, and optionally prints memory usage.

## Dependencies
It depends on nearly every core rust-analyzer layer: `project_model`, `load_cargo`, `hir`, `hir_def`, `hir_ty`, `ide`, `ide_db`, `syntax`, `vfs`, `profile`, `rayon`, `oorandom`, and `rustc_hash`. It also uses CLI helpers from `cli.rs`.

## Integration Points
This command is a benchmark and diagnostic integration point for the full analyzer pipeline. It exercises workspace loading, build-script/proc-macro configuration, HIR DB queries, type inference, MIR lowering, const eval, data layout, IDE diagnostics, inlay hints, annotations, metrics, and memory accounting.

## Risks
The command can be expensive on large workspaces and can mutate files when `--validate-term-search` is enabled, although it attempts to restore original text. Many phases intentionally ignore or count failures rather than aborting, so a successful process exit may still include failed analyses. Parallel inference only covers bodies and intentionally leaves some signature/variant paths disabled. The unsafe type garbage collection call requires the surrounding cache cleanup assumptions to remain valid.

## Test/Build Signals
Runtime stderr reports phase timings and counts. `RA_METRICS` emits machine-readable metrics. CSV output can list unknown and mismatched types. Verbose memory reports and phase failure percentages are primary build/benchmark signals.
