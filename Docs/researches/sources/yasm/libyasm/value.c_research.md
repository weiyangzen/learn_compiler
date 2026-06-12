# Research: sources/yasm/libyasm/value.c

## Purpose
Implements `yasm_value`, the core split representation of expressions into absolute, relative, WRT/SEG, right-shift, current-position, and warning/signedness components.

## Important APIs/Data Structures
Important APIs are `yasm_value_initialize`, `yasm_value_init_sym`, `yasm_value_init_copy`, `yasm_value_delete`, `yasm_value_set_curpos_rel`, `yasm_value_finalize`, `yasm_value_finalize_expr`, `yasm_value_get_intnum`, `yasm_value_output_basic`, and `yasm_value_print`. Internal `value_finalize_scan` recognizes legal symbolic forms.

## Control Flow
Initialization fills fields. Finalization simplifies the expression, strips exactly sized top-level masks to set `no_warn`, handles trivial integer/register/float/symbol cases, scans for one legal relative symbol with optional `SEG`, `WRT`, or `SHR`, then re-simplifies zero absolute expressions to NULL. Output first resolves float or integer absolute portions, tries same-section PC-relative values, otherwise returns relocation-needed or writes bytes via architecture callbacks.

## Dependencies
Depends on `util.h`, `libyasm-stdint.h`, `coretype.h`, `bitvect.h`, `errwarn.h`, `intnum.h`, `floatnum.h`, `expr.h`, `value.h`, `symrec.h`, `bytecode.h`, `section.h`, and `arch.h`.

## Integration Points
Integrates almost every backend that emits immediates, displacements, data, or relocations; object formats use it to decide whether a value can be output directly or needs relocation.

## Risks
Risks include expression forms outside the supported split model, a hard 32-term add limit, PC-relative distance off-by-one errors, mutation of expression trees during finalization/output, and warning suppression if masks are misidentified.

## Test/Build Signals
Build signal is libyasm compilation. Test signals include the value-related ASM fixtures in this work item, especially symbol cancellation, masks, shifts, and invalid symbolic arithmetic.
