# Research: sources/rust/compiler/rustc_session/src/config.rs

## Purpose

This file is the central command-line and session-configuration module for rustc. It defines the option data model, output naming logic, target/config construction, CLI parsing helpers, unstable option gating, and dependency-tracking hashing for configuration values.

## Important APIs/Data Structures

The file defines many option enums and structs, including `Strip`, `CFGuard`, `CFProtection`, `OptLevel`, `Lto`, `LtoCli`, `InstrumentCoverage`, `CoverageOptions`, `Offload`, `AutoDiff`, `AnnotateMoves`, `InstrumentXRay`, `LinkerPluginLto`, `LinkSelfContained`, `LinkerFeaturesCli`, `FmtDebug`, `SwitchWithOptPath`, `SymbolManglingVersion`, `DebugInfo`, `SplitDwarfKind`, `OutputType`, `ErrorOutputType`, `OutputTypes`, `Externs`, `ExternEntry`, `ExternLocation`, `Input`, `OutFileName`, `OutputFilenames`, `Sysroot`, `EntryFnType`, `Passes`, `BranchProtection`, `PpMode`, `WasiExecModel`, `ProcMacroExecutionStrategy`, `DumpMonoStatsFormat`, `PatchableFunctionEntry`, `Polonius`, `InliningThreshold`, `FunctionReturn`, and `MirIncludeSpans`.

Major functions include `build_session_options`, `build_configuration`, `build_target_config`, `rustc_optgroups`, `parse_externs`, `parse_crate_edition`, `parse_error_format`, `parse_json`, `parse_color`, `parse_target_triple`, `parse_crate_types_from_list`, and output filename helpers.

## Control Flow

`build_session_options` is the main assembly pipeline. It parses color, edition, JSON/error formatting, crate types, unstable options, lint options, output types, codegen options, target triple, print requests, native libraries, externs, remap paths, pretty-print mode, logical environment, sysroot, search paths, and working directory. Along the way it enforces incompatibilities such as profile-generate vs profile-use, coverage vs profile options, embed-bitcode vs LTO, unstable linker settings, and invalid dependency graph combinations.

`build_configuration` disallows incoherent user-specified builtin cfgs, then extends user cfgs with target/session defaults. `build_target_config` loads built-in or JSON target specs, emits target warnings, validates pointer width, and suggests nearby target triples on failure.

Output flow is handled by `OutputTypes`, `OutFileName`, and `OutputFilenames`, which choose artifact paths, temp paths, DWARF paths, stdout handling, and long filename shortening.

## Dependencies

This module depends on the config submodules `cfg`, `externs`, `native_libs`, `print_request`, and `sigpipe`; the generated `options` module; rustc diagnostics, spans, target specs, feature gates, lint levels, search paths, file search, stable hashing, and `getopts`.

## Integration Points

The compiler driver uses `rustc_optgroups` for option registration and `build_session_options` to produce `Options`. Later compiler phases inspect `Options`, `CodegenOptions`, `UnstableOptions`, `OutputFilenames`, `Externs`, and cfg data to decide parsing, linting, codegen, linking, metadata, diagnostics, incremental compilation, and output emission behavior.

The `dep_tracking` submodule is the bridge to incremental compilation: selected option values implement `DepTrackingHash`, and `stable_hash` combines them into deterministic hashes.

## Risks

This file is high risk because many command-line combinations interact. Adding an option requires thinking about parsing, stability gating, dependency tracking, defaults, target modifiers, help text, and whether it changes crate hashes. Output path logic must preserve deterministic naming while avoiding filesystem length limits. Several maps are intentionally `BTreeMap`/`BTreeSet` for stable hashing; replacing them with hash maps would affect incremental correctness.

## Test/Build Signals

Local tests for specific helpers live in submodules such as `config/externs/tests.rs` and `config/native_libs/tests.rs`. Broader behavior is normally validated by rustc UI tests for command-line flags, cfgs, output paths, and diagnostics. Successful crate build also validates that generated `options` definitions align with the types in this file.
