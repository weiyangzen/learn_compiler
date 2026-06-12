# Research: sources/nasm/include/labels.h

## Purpose
`labels.h` declares label classification and lookup interfaces shared between expression evaluation, output backends, and assembler state.

## Important APIs/Data Structures
- `enum label_type` distinguishes nonexistent, unknown, normal, global, extern, common, and special labels.
- `lookup_label()` resolves a label to type, segment, and offset.
- `is_extern()` tests whether a label type is externally resolved (`LBL_EXTERN` or `LBL_COMMON`).
- `global_offset_changed` signals offset changes across passes.

## Control Flow
The header provides only the `is_extern()` inline helper. Actual label lookup and pass-change tracking are implemented elsewhere.

## Dependencies
It includes `compiler.h` for booleans and integer types.

## Integration Points
`nasm.h` includes this header and uses label types in output-format callbacks and expression relocation handling. Output formats and expression evaluators use the type distinctions to decide relocation, symbol definition, and external references.

## Risks
The numeric ordering of `LBL_EXTERN` and `LBL_COMMON` is encoded in `is_extern()`. Adding new external-like types requires updating that helper. Pass convergence depends on `global_offset_changed` being maintained accurately elsewhere.

## Test/Build Signals
Assembler tests should cover local, global, extern, common, special, undefined, and forward labels, including pass-stability behavior.
