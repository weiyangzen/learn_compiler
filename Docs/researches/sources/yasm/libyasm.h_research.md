# Research: sources/yasm/libyasm.h

## Purpose
`libyasm.h` is the primary public aggregation header for libyasm. It gives clients a single include that pulls in the core types, diagnostics, number/expression/value APIs, bytecode/section/instruction APIs, module interfaces, file helpers, and utility data structures.

## Important APIs/Data Structures
The file does not define new runtime APIs, but aggregates public headers such as `coretype.h`, `valparam.h`, `linemap.h`, `errwarn.h`, `intnum.h`, `floatnum.h`, `expr.h`, `value.h`, `symrec.h`, `bytecode.h`, `section.h`, `insn.h`, `arch.h`, `dbgfmt.h`, `objfmt.h`, `listfmt.h`, `parser.h`, `preproc.h`, `file.h`, `module.h`, `hamt.h`, and `md5.h`. Under `YASM_PYXELATOR` it provides placeholder typedefs instead of including system headers.

## Control Flow
There is no runtime control flow. Preprocessor flow selects either pyxelator typedefs or standard includes (`stdio.h`, `stdarg.h`, `libyasm-stdint.h`), then includes libyasm component headers in dependency order.

## Dependencies
It depends on generated/configured `libyasm-stdint.h`, standard C headers, and the full set of libyasm public headers. Include ordering matters because later headers use types from earlier headers.

## Integration Points
The frontends include `libyasm.h` as their main library interface. External embedders of libyasm would also include this file to access module loading, object creation, parsing, output, and diagnostics.

## Risks
As an umbrella header, it increases rebuild scope and exposes include-order fragility. Any public-header portability issue can surface for all consumers. The `YASM_PYXELATOR` typedef branch must remain synchronized with actual system types expected by parsed headers.

## Test/Build Signals
A compile-only test that includes `libyasm.h` from C and, if supported, C++ validates public-header hygiene. Frontend builds are broad integration signals because they use many of the aggregated APIs.
