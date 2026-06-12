# Research: sources/valgrind/include/pub_tool_guest.h

## Purpose

`pub_tool_guest.h` selects the correct VEX guest-state structure for the configured guest architecture and aliases it as `VexGuestArchState` for tool code.

## Important APIs and Data Structures

The sole exported data structure is the typedef `VexGuestArchState`. Depending on `VGA_*`, it maps to `VexGuestX86State`, `VexGuestAMD64State`, `VexGuestPPC32State`, `VexGuestPPC64State`, `VexGuestARMState`, `VexGuestARM64State`, `VexGuestS390XState`, `VexGuestMIPS32State`, `VexGuestMIPS64State`, or `VexGuestRISCV64State`. The header includes the matching `libvex_guest_*.h`.

## Control Flow

There is no runtime flow. Compile-time architecture selection chooses exactly one VEX guest header and typedef. Unknown architectures fail through `#error`.

## Dependencies

It depends directly on VEX guest-state headers and the platform architecture macros `VGA_x86`, `VGA_amd64`, `VGA_ppc32`, `VGA_ppc64be`, `VGA_ppc64le`, `VGA_arm`, `VGA_arm64`, `VGA_s390x`, `VGA_mips32`, `VGA_nanomips`, `VGA_mips64`, and `VGA_riscv64`.

## Integration Points

Tools that need to inspect guest state layout can include this header to use an architecture-neutral `VexGuestArchState` spelling. It complements lower-level register offset APIs in `pub_tool_machine.h`.

## Risks

The alias hides architecture-specific fields but does not make guest state portable. Code that assumes a field exists for all aliases will break on other architectures. New guest architectures require updating the branch list.

## Test and Build Signals

The main signal is successful compilation for every supported `VGA_*` target. Architecture-specific tests that read guest-state offsets or fields can reveal incorrect alias selection.
