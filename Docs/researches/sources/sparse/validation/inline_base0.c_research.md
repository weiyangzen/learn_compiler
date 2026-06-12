# Research: sources/sparse/validation/inline_base0.c

## Purpose
`sources/sparse/validation/inline_base0.c` is a Sparse validation fixture for inline expansion and early inline parsing behavior. The harness names the scenario `inline_base0`. It feeds a focused C fragment to Sparse so parser, type checker, or linearization behavior can be compared with the embedded expectation.

## Important APIs/Data Structures
- Functions or callable symbols: `add`, `foo0`, `foo1`, `foo2`.

## Control Flow
The exercised flow includes explicit returns (4). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -Wno-decl $file` for this file or for the named input set. The reportable integration point is the front-end parser/type-checker diagnostics and, where requested, emitted linear IR. The embedded expected output acts as a golden file, so instruction spelling and ordering matter.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.

## Test/Build Signals
- `check-name`: inline_base0
- `check-command`: test-linearize -Wno-decl $file
- Expected output/IR block has 17 non-empty line(s); representative text: `foo0:`.
