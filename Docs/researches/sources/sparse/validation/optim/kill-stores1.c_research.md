# Research: sources/sparse/validation/optim/kill-stores1.c

## Purpose
`sources/sparse/validation/optim/kill-stores1.c` is a Sparse validation fixture for linear optimizer simplification and canonicalization. The harness names the scenario `kill-stores1`. It primarily validates optimizer rewrites on Sparse linear IR, including canonicalization, CSE, simplification, and dead-code cleanup.

## Important APIs/Data Structures
- Types/data structures: `struct s`.
- Functions or callable symbols: `foo0`, `foo1`, `foo2`, `foo3`, `foo4`, `foo5`.
- Objects/globals touched by the test: `c`, `p`, `t`.

## Control Flow
The file is declaration-, initializer-, or preprocessor-oriented, so executable control flow is minimal; the harness observes parser, type, preprocessing, or IR output instead of runtime paths.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl $file` for this file or for the named input set. The reportable integration point is optimized linear IR after Sparse simplification passes.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.

## Test/Build Signals
- `check-name`: kill-stores1
- `check-command`: test-linearize -Wno-decl $file
- Additional harness directives: `check-output-excludes`.
