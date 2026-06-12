# Research: sources/valgrind/coregrind/m_gdbserver/valgrind-low-x86.c

## Purpose
`valgrind-low-x86.c` implements the 32-bit x86 low-level target adapter for Valgrind gdbserver. It exposes GDB's i386 register model and maps supported values into `VexGuestX86State`.

## Important APIs/data structures
- `regs[]` defines GPRs, `eip`, `eflags`, segment registers, x87 stack registers, x87 control/status/tag fields, XMM registers, `mxcsr`, and Linux `orig_eax`.
- `expedite_regs[]` prioritizes `ebp`, `esp`, and `eip`.
- `get_pc` and `set_pc` access `eip`.
- `transfer_register` maps GDB register order to VEX x86 fields, including x87 conversion between GDB's 80-bit format and VEX's 64-bit representation.
- `target_xml` selects Linux i386 XML descriptions and Valgrind-shadow variants.
- `target_get_dtv` computes the DTV location from the x86 thread segment base/state.

## Control flow
`x86_init_architecture` installs `low_target`. Register operations split absolute register numbers into normal/shadow set and local register number. Supported fields are copied with `VG_(transfer)`; unmodeled segment and system registers report no change.

## Dependencies
The file depends on shared gdbserver headers, register definitions/cache helpers, `valgrind_low.h`, Valgrind thread state, and VEX x86 guest helpers for flags and floating-point state.

## Integration points
`target.c` selects this adapter under `VGA_x86`. Its register table must align with i386 XML target descriptions and the register cache. DTV support feeds the generic TLS resolver.

## Risks
Several architectural values are approximate or unimplemented, especially segment registers, `orig_eax`, and full x87 status. The 80-bit/64-bit floating-point conversion is inherently lossy. Register numbering is historically constrained by GDB's i386 packet layout.

## Test/build signals
Validation should include i386 GDB attachment, register reads/writes for GPRs and `eip`, x87 and XMM display, inferior calls that move `esp`, shadow-register mode, and TLS variable lookup.
