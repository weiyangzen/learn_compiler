# Research: sources/sparse/validation/memops/kill-redundant-store0.c

## Purpose
`sources/sparse/validation/memops/kill-redundant-store0.c` is a Sparse validation fixture for memory operation optimization and alias-sensitive cleanup. The harness names the scenario `kill-redundant-store0`. It primarily validates memory-operation cleanup: redundant stores/loads may be killed only when aliasing and volatility permit it.

## Important APIs/Data Structures
- Functions or callable symbols: `foo`.
- Objects/globals touched by the test: `i`.

## Control Flow
The file is declaration-, initializer-, or preprocessor-oriented, so executable control flow is minimal; the harness observes parser, type, preprocessing, or IR output instead of runtime paths.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl $file` for this file or for the named input set. The reportable integration point is alias-sensitive load/store cleanup in the linear optimizer.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.

## Test/Build Signals
- `check-name`: kill-redundant-store0
- `check-command`: test-linearize -Wno-decl $file
- Additional harness directives: `check-output-excludes`.
