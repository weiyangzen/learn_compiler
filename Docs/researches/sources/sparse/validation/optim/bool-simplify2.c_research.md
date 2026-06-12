# Research: sources/sparse/validation/optim/bool-simplify2.c

## Purpose
`sources/sparse/validation/optim/bool-simplify2.c` is a Sparse validation fixture for linear optimizer simplification and canonicalization. The harness names the scenario `bool-simplify2`. It primarily validates optimizer rewrites on Sparse linear IR, including canonicalization, CSE, simplification, and dead-code cleanup.

## Important APIs/Data Structures
- Types/data structures: `uint`, `bool`.
- Functions or callable symbols: `ini`, `bni`, `ioii`, `iaii`, `boii`, `baii`, `ioiii`, `iaiii`, `boiii`, `baiii`, `inb`, `bnb`, `iobb`, `iabb`, `bobb`, `babb`, plus 4 more.

## Control Flow
The exercised flow includes explicit returns (20). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize $file` for this file or for the named input set. The reportable integration point is optimized linear IR after Sparse simplification passes. The embedded expected output acts as a golden file, so instruction spelling and ordering matter.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.

## Test/Build Signals
- `check-name`: bool-simplify2
- `check-command`: test-linearize $file
- Expected output/IR block has 136 non-empty line(s); representative text: `ini:`.
