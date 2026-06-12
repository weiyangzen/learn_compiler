# Research: sources/rust/src/bootstrap/src/core/build_steps/synthetic_targets.rs

## Purpose
This file creates bootstrap-only synthetic target specifications derived from built-in rustc targets. It lets bootstrap alter target JSON for narrow internal build/test needs without adding those variants to rustc's permanent target list.

## Important APIs/Data Structures
- `MirOptPanicAbortSyntheticTarget { compiler, base }` is a `Step` that returns a synthetic `TargetSelection`.
- `create_synthetic_target` is the shared helper that dumps a base target spec, mutates its JSON, writes it to the build output, and registers it as a synthetic target.

## Control Flow
`MirOptPanicAbortSyntheticTarget::run` calls `create_synthetic_target` with suffix `miropt-abort` and a customization that sets `"panic-strategy": "abort"`. The helper rejects recursive synthetic bases, constructs a name like `<base>-synthetic-<suffix>`, creates `build/.../synthetic-target-specs/<name>.json`, and handles dry-run by writing placeholder text. In real runs it invokes the selected rustc with `--target <base> -Zunstable-options --print target-spec-json`, sets `RUSTC_BOOTSTRAP=1`, parses the JSON, removes `is-builtin`, applies the caller customization, writes pretty JSON, and returns `TargetSelection::create_synthetic`.

## Dependencies
The file depends on `Compiler`, bootstrap `Builder`, `Step`, `ShouldRun`, `TargetSelection`, serde JSON, filesystem writes, and `builder.rustc_cmd`.

## Integration Points
Synthetic targets are not command-line runnable (`should_run` returns `never`) and are intended to be ensured by other bootstrap steps that need adjusted target behavior. The generated JSON path is passed back through `TargetSelection` so later rustc invocations can use it as a target spec.

## Risks
The helper assumes rustc's emitted target spec is a JSON object and that removing `is-builtin` is sufficient for re-use as a custom spec. Recursive synthetic targets are intentionally rejected to avoid compounding hidden target mutations. Dry-run writes non-JSON placeholder content, so callers must not try to parse it during dry-run.

## Test/Build Signals
Signals are downstream steps that ensure `MirOptPanicAbortSyntheticTarget` and then compile with the returned target. A successful run leaves a pretty JSON spec in `synthetic-target-specs`; failures would come from rustc target-spec printing, JSON parsing, filesystem writes, or downstream rustc target loading.
