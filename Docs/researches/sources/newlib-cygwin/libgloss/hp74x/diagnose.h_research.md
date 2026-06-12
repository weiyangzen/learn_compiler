# Research: sources/newlib-cygwin/libgloss/hp74x/diagnose.h

## Purpose
PA-RISC diagnostic constants for firmware/PDC calls, I/O services, processor state, and memory-map structures. HP PA-RISC HP 9000/74x libgloss board-support and monitor-debugger code for booting, console I/O, exception vectors, and GDB remote-stub behavior.

## Important APIs/Data Structures
Key macros/constants: `CPU_DIAG_0_L2IHPMC_BIT`, `CPU_DIAG_0_L2DHPMC_BIT`, `CPU_DIAG_0_L1IHPMC_BIT`, `CPU_DIAG_0_L2PARERR_BIT`, `CPU_DIAG_0_PREV_HPMC_PREP_BIT`, `CPU_DIAG_0_PWR_FAIL_BIT`, `CPU_DIAG_0_EXPECT_HPMC_BIT`, `CPU0_MASK`, `CPU_DIAG_0_BOOTING_BIT`, `CPU_DIAG_0_DHPMC_BIT`, `CPU_DIAG_0_ILPMC_BIT`, `CPU_DIAG_0_HTOC_BIT`, `SHDW_GR`, `i13BREAK`, `i5REG`, `i5BP`.

## Control Flow
Control flow follows the local target-support role: setup functions initialize state or metadata, service functions translate newlib calls into target monitor operations, and helper routines return simple status values to the caller.

## Dependencies
Local HP PA-RISC monitor contracts dominate: PDC/IODC calls, `hppa-defs.h`, IVA/vector setup, linker symbols, and HP tool commands in the makefile.

## Integration Points
Integrated by the hp74x makefile into `crt0.o`, `hppa.o`, boot/test images, and the remote debugger path used by PA-RISC target firmware. Consumers include sibling C/assembly files that need shared constants to match the monitor ABI.

## Risks
Main risk is semantic drift from the target monitor ABI or from newlib expectations for return values and exported symbol names.

## Test/Build Signals
The hp74x makefile has `test`, `checksum`, and `boot` targets that link `test`, produce a raw image, and manipulate an HP LIF volume.
