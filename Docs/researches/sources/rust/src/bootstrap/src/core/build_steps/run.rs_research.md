# Research: sources/rust/src/bootstrap/src/core/build_steps/run.rs

## Purpose
This file implements `x run` steps for in-repository tools and generated maintenance artifacts. It covers release manifest generation, stage0 bumping, Miri and rustfmt execution, license/copyright generation, shell completions, help text, Unicode tables, feature dumps, coverage-dump, and a deliberate cyclic-step test hook.

## Important APIs/Data Structures
- `BuildManifest`, `BumpStage0`, `ReplaceVersionPlaceholder`, `Miri`, `CollectLicenseMetadata`, `GenerateCopyright`, `GenerateWindowsSys`, `GenerateCompletions`, `UnicodeTableGenerator`, `FeaturesStatusDump`, `CyclicStep`, `CoverageDump`, `Rustfmt`, and `GenerateHelp` are `Step` types.
- `get_completion_paths` returns shell generator/output-path pairs for `x.py` and `x`.
- `get_help_path` returns the checked-in generated help path.
- `Miri` and `Rustfmt` use `RustcPrivateCompilers` and force at least stage 1 unless the user explicitly requests otherwise.

## Control Flow
Each step maps a path or alias to one concrete action. Tool-run steps generally build a tool through `builder.tool_cmd` or `tool::prepare_tool_cargo`, append bootstrap free arguments, then run it. `BuildManifest` validates dist signing/upload config and passes the current date, dist dir, address, and channel. `Miri` builds Miri, builds a target Miri sysroot, then runs Miri through Cargo with target/sysroot/edition arguments. `GenerateCopyright` ensures submodules or vendors crates, then passes manifest, metadata, source, vendor, and cargo paths through environment variables. `GenerateCompletions` and `GenerateHelp` write generated files directly from clap output. `CyclicStep` recursively ensures itself to exercise cycle detection.

## Dependencies
The file depends on tool step constructors, vendor helpers, dist directory helpers, test Miri sysroot support, clap completion generators, Git untracked-file detection, command helpers, target selection, and bootstrap mode/kind metadata.

## Integration Points
It is reached from `./x.py run <path-or-alias>`. Outputs update checked-in or build-output artifacts such as completions under `src/etc/completions`, `src/etc/xhelp`, Unicode data, license metadata, copyright HTML, `features-status-dump.json`, and generated Windows bindings. Miri and rustfmt integrate with the in-tree tool workspaces and stage compiler selection.

## Risks
Several steps mutate checked-in files, so running them accidentally can dirty the tree. `BuildManifest` panics without dist signing/upload config. `CollectLicenseMetadata` warns that untracked files can skew reports. Stage 0 is rejected for Miri and run-rustfmt because those tools do not work correctly there. Generated completions and help must stay synchronized with CLI definitions.

## Test/Build Signals
Signals include targeted commands such as `x run src/tools/miri`, `x run src/tools/rustfmt`, `x run generate-completions`, `x run generate-help`, `x run src/tools/unicode-table-generator`, and `x run cyclic-step`. Expected generated-file diffs, tool exit statuses, and bootstrap cycle detection are the main feedback.
