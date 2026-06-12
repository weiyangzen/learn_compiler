# Research: sources/nasm/asm/exprlib.c

## Purpose
`exprlib.c` provides classification and accessor helpers for NASM expression vectors. These helpers decide whether an expression is scalar, relocatable, unknown, self-relative, or WRT-qualified, and extract relocation value/segment/WRT fields.

## Important APIs/Data Structures
- `is_simple()` accepts pure scalars and far-absolute scalar forms.
- `is_really_simple()` accepts only pure scalar vectors.
- `expr_class()` returns `enum expr_classes` flags describing registers, constants, unknowns, WRT, segment bases, absolute segments, self-relative terms, and complexity.
- `is_reloc()`, `is_unknown()`, `is_just_unknown()`, and `is_self_relative()` are classification wrappers.
- `reloc_value()`, `reloc_seg()`, and `reloc_wrt()` extract scalar addend, segment, and WRT segment from relocatable vectors.
- Inputs are `expr` vectors terminated by type `0`.

## Control Flow
Most functions iterate vector terms linearly. `is_simple()` and `is_really_simple()` skip zero-valued terms, verify an `EXPR_SIMPLE` term, and then reject disallowed remaining terms. `expr_class()` accumulates class flags by term type and value, detecting multiple segment terms, register expressions, complex segment arithmetic, and self-relative subtraction of the current segment. Accessors then scan for the first relevant term or return defaults such as `0` and `NO_SEG`.

## Dependencies
The module includes `nasm.h` and uses expression constants, register/class constants, `enum expr_classes`, `location.segment`, and `NO_SEG`.

## Integration Points
`eval.c` uses these helpers while parsing expressions. Directive logic uses them to validate constants and relocatable operands. Assembler emission uses operand fields derived from these classifications to choose raw data versus relocations, relative addressing, and segment output.

## Risks
The expression-vector representation is order-sensitive in some helpers and classification-sensitive in all downstream code. `reloc_value()` returns only the first simple scalar term, assuming vectors are normalized by the evaluator. `expr_class()` encodes NASM relocation semantics, including current-segment subtraction and far-absolute segment treatment; changing those rules can affect every output backend. `is_simple()` and `is_really_simple()` intentionally differ, and using the wrong one can allow far-absolute values where true constants are required.

## Test/Build Signals
Tests should classify zero vectors, simple constants, far-absolute expressions, unknown-only and mixed-unknown expressions, registers and register expressions, relocatable segment+offset vectors, WRT vectors, self-relative vectors, multiple-segment complex expressions, and zero-valued ignored terms.
