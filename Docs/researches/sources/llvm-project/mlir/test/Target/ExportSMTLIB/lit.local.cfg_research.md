# Research: sources/llvm-project/mlir/test/Target/ExportSMTLIB/lit.local.cfg

## Purpose
Adds an optional LIT feature for SMT-LIB export tests when the Z3 prover executable is discoverable.

## Important APIs and Data Structures
Uses `lit.util.which`, `config.environment`, and `config.available_features`. The only feature added here is `z3-prover`.

## Control Flow
At configuration time the file searches for `z3` on the test PATH. If present, it records `z3-prover` in the available feature set; otherwise it leaves tests to be skipped by their own feature requirements.

## Dependencies
Depends on the LIT utility module and the PATH inherited into `config.environment`. It does not require or import MLIR-specific Python helpers directly.

## Integration Points
The feature gates SMT-LIB target/export tests that need solver-backed validation. Tests in this subtree can use `REQUIRES: z3-prover` to avoid failing on builders without Z3.

## Risks
A stale or incompatible `z3` on PATH may make tests run but fail later. Conversely, a valid solver outside PATH will not be detected unless the environment is configured before LIT starts.

## Test and Build Signals
The configuration signal is the presence of `z3-prover` in LIT's available features. Build bots without Z3 should report these tests as unsupported rather than failed.
