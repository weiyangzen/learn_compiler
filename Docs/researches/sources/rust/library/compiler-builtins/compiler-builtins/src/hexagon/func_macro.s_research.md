# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/hexagon/func_macro.s

## Purpose
Defines small assembler macros used by Hexagon assembly builtins to declare functions, sizes, alignment, and fallthrough tail-call boundaries.

## Important APIs/Data Structures
`FUNCTION_BEGIN name` emits `.text`, `.p2align 5`, `.globl`, `.type`, and the label. `FUNCTION_END name` emits `.size`. `FALLTHROUGH_TAIL_CALL name0 name1` closes one symbol and opens another at the same instruction address.

## Control Flow
There is no runtime control flow. The macros expand at assembly time to create correct ELF symbol metadata around function bodies.

## Dependencies
Depends on the Hexagon assembler's macro facility and ELF-style directives. Other assembly files include or otherwise rely on these names being defined by the build.

## Integration Points
Used by listed Hexagon integer and memcpy assembly files. It standardizes symbol metadata for compiler-builtins and QDSP alias compatibility.

## Risks
Incorrect alignment, `.size`, or `.type` emission can break unwinding, symbolization, linker garbage collection, or ABI expectations across many assembly routines. The fallthrough macro is especially sensitive because two symbols share code layout.

## Test/Build Signals
A successful Hexagon assembly build using files that invoke `FUNCTION_BEGIN` and `FUNCTION_END` is the primary signal. Object inspection should show function type, global binding, alignment, and correct sizes.
