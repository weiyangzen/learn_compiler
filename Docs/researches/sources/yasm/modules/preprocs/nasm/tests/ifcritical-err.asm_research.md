# Research: sources/yasm/modules/preprocs/nasm/tests/ifcritical-err.asm

## Purpose
Ensures a `%if` expression involving an assembly-time symbol length reports an error rather than crashing under Yasm's once-parse model.

## Important APIs/Data Structures
Uses `equ`, `$`, label arithmetic, and `%if teststringlen>100`.

## Control Flow
The fixture defines a string, computes `teststringlen`, then asks the preprocessor to evaluate it in a critical `%if`; the expected outcome is diagnostic failure, not output.

## Dependencies
Depends on NASM preprocessor expression evaluation via `nasm_evaluate` and Yasm symbol resolution semantics.

## Integration Points
Run by `nasmpp_test.sh`, with expected diagnostics captured in `ifcritical-err.errwarn`.

## Risks
Critical-expression behavior crosses preprocessor and assembler symbol phases, so evaluator changes may alter the error text or timing. The comment notes this intentionally differs from NASM compatibility.

## Test/Build Signals
Passing means Yasm exits with an expected error and no crash.
