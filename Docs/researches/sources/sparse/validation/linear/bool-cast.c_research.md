# Research: sources/sparse/validation/linear/bool-cast.c

## Purpose
`sources/sparse/validation/linear/bool-cast.c` is a Sparse validation fixture for boolean conversion and canonicalization. The harness names the scenario `bool-cast`. It primarily validates the linearizer: parsing produces a typed symbol tree, then Sparse emits linear IR with expected instructions and basic blocks.

## Important APIs/Data Structures
- Types/data structures: `u32`, `s32`, `vdp`, `sip`, `dbl`, `le16`.
- Functions or callable symbols: `fun`, `fs32_i`, `fs32_e`, `fu32_i`, `fu32_e`, `fvdp_i`, `fvdp_e`, `fsip_i`, `fsip_e`, `ffun_i`, `ffun_e`, `fres_i`, `fres_e`, `fdbl_i`, `fdbl_e`.
- Attributes under test: `bitwise`.

## Control Flow
The exercised flow includes explicit returns (14). Sparse must preserve the intended reachability and diagnostic behavior while building symbols and, when requested, linear IR.

## Dependencies
has no source-level include dependency; it relies on Sparse builtins, command-line options, and validation harness conventions.

## Integration Points
The validation harness invokes `test-linearize -m64 -fdump-ir=linearize $file` for this file or for the named input set. The reportable integration point is Sparse linearization output, usually checked with `test-linearize` or equivalent `sparse -vir` options.

## Risks
- Expected linear IR is sensitive to instruction naming, basic-block cleanup, phi ordering, and target word-size assumptions.
- Data-model flags affect type sizes and pointer arithmetic, so the result can drift when target defaults or option parsing change.
- GNU attribute grammar and attribute propagation must stay consistent across declarations, function pointers, and redeclarations.

## Test/Build Signals
- `check-name`: bool-cast
- `check-command`: test-linearize -m64 -fdump-ir=linearize $file
- `check-assert`: sizeof(void*) == 8 && sizeof(long) == 8 && sizeof(double) == 8
- Additional harness directives: `check-output-excludes`.
