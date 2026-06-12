# Research: sources/uclibc-ng/ldso/ldso/bfin/resolve.S

## Purpose
Implements the Blackfin lazy PLT resolver trampoline `__dl_linux_resolve`, preserving argument registers, calling the C resolver, and tail-jumping through the resolved function descriptor.

## Important APIs/Data Structures
Exports hidden global `__dl_linux_resolve. Calls __dl_linux_resolver. Uses Blackfin registers P1`, `P3`, `R0-R2`, `RETS`, `stack slots`, `and struct funcdesc_value` layout where offset zero is entry point and offset four is GOT value.

## Control Flow
The PLT supplies the lazy relocation number near the PLT entry and the caller GOT. The stub saves arguments, loads module and relocation arguments, calls the C resolver, reads the returned descriptor, restores original arguments, and jumps to the descriptor entry with the descriptor GOT in `P3`.

## Dependencies
Depends on the FDPIC PLT ABI and the C resolver returning a pointer to a populated function descriptor. It must assemble with Blackfin instruction syntax.

## Integration Points
Used by `INIT_GOT`/PLT setup as the lazy binding target for Blackfin FDPIC modules.

## Risks
The trampoline preserves only the registers assumed to carry call arguments. Any ABI drift or descriptor layout change would break lazy calls.

## Test/Build Signals
Assembler/linker success verifies symbol names and instruction support. Runtime validation is a first call through a lazy PLT entry preserving original arguments and transferring to the resolved function.
