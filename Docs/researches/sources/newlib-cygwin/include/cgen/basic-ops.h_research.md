# Research: sources/newlib-cygwin/include/cgen/basic-ops.h

## Purpose
`cgen/basic-ops.h` defines basic arithmetic, logical, comparison, rotate, extension, zero-extension, and truncation operations used by CGEN-generated instruction semantics. It supplies a macro/function vocabulary over the CGEN mode typedefs.

## Important APIs/Data Structures
Important APIs are the mode-suffixed operation macros such as `ADDQI`, `SUBHI`, `MULSI`, `DIVDI`, `SRLQI`, `SLLSI`, `EQDI`, `LTUDI`, `EXTQISI`, `ZEXTHIDI`, and `TRUNCDISI`. Rotate helpers such as `RORQI`, `ROLQI`, `RORHI`, `ROLSI`, and `ROLDI` are declared as extern functions. `SEMOPS_INLINE` controls inline definitions under GCC.

## Control Flow
Most operations expand directly as expressions. Preprocessor branches choose whether 64-bit operations are extern declarations or direct C operators, depending on compiler/platform configuration. Generated code invokes these names as semantic primitives rather than manually spelling casts and operators.

## Dependencies
The header includes `<assert.h>` and depends on mode names such as `BI`, `QI`, `HI`, `SI`, `DI`, and their unsigned variants being defined by CGEN mode headers or generated code.

## Integration Points
CGEN-generated simulator and opcode semantics include this header to keep operation names stable across architectures. Backend support libraries must provide extern rotate and, when required, 64-bit helper implementations.

## Risks
Macros evaluate arguments directly, so expressions with side effects can behave unexpectedly. C signed overflow and right-shift behavior can be target/compiler sensitive. Division/modulo macros do not guard against zero divisors. Extern-vs-macro selection must match available helper definitions during linking.

## Test/Build Signals
Build signals include successful compilation and linkage of CGEN simulators. Behavioral tests should cover signed and unsigned comparisons, shifts at boundary counts, rotate helpers, sign/zero extension, truncation, negative division/modulo, and helper availability when inline mode changes.
