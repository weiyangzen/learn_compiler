# Research: sources/newlib-cygwin/libgloss/csky/io-semi.S

## Purpose
int __hosted (int sys_operate, int *args); .global __hosted .type   __hosted, @function The file is 22 lines and belongs to the `csky` libgloss area.

## Important APIs/data structures
- Assembly/linker-visible labels: `http`, `__hosted`.

## Control flow
- When `HOSTED` is enabled, the wrapper fills a four-word `gdb_parambuf_t`, calls `__hosted(function, parameters)`, translates returned errno, and returns the host result; otherwise it usually fails with `ENOSYS`.

## Dependencies
- Runtime/link dependencies: board-provided `__hosted` / `__io_hosted` bridge.

## Integration points
- Integrated as a csky support object alongside startup and syscall objects in the libgloss BSP library.

## Risks
- The main risk is accidental drift from the architecture ABI or from the sibling build objects that expect these names and sections.

## Test/build signals
- No standalone unit test is implied; the practical signal is successful architecture libgloss build plus simulator execution of a small libc-using program.

## File-Specific Notes
- Notable implementation tokens are `__hosted`.
- Source comments identify the component as: int __hosted (int sys_operate, int *args); .global __hosted
