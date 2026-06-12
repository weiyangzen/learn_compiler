# Research: sources/newlib-cygwin/libgloss/mips/include/mips/mt.h

## Purpose
Defines MIPS MT ASE register bits and access helpers for virtual processors, thread contexts, shadow register sets, and MT instructions.

## Important APIs/Data Structures
Important masks include `MVPCONTROL_*`, `MVPCONF*`, `VPECONTROL_*`, `VPECONF*`, `TCSTATUS_*`, `TCBIND_*`, `TCHALT_H`, and `SRSCONF*`. Accessors include `mips32_get/set/xchmvpcontrol`, VPE/TC/SRSConf register helpers, targeted-register helpers through `mftc0/mttc0` and `mftgpr/mttgpr`, `mips32_mt_settarget`, `mips32_mt_gettarget`, and MT intrinsics `mips_mt_fork`, `mips_mt_yield`, `mips_mt_dmt/emt`, and `mips_mt_dvpe/evpe`.

## Control Flow
The header defines register bits first, then assembler aliases or C inline accessors. Targeted MT helpers require setting the target TC/VPE before reading or writing remote state. Disable/enable macros return prior state bits after emitting MT instructions and hazard barriers.

## Dependencies
Includes `<mips/m32c0.h>` and `<mips/mips32.h>`. Requires assembler support for `.set mt`, `mftc0`, `mttc0`, `fork`, `yield`, `dmt`, `emt`, `dvpe`, and `evpe`.

## Integration Points
Used by HAL or RTOS code managing multiple MIPS thread contexts or VPEs. It builds on CP0 helpers from `m32c0.h`.

## Risks
MT register access is privileged and target-sensitive. Targeted access macros are unsafe if `mips32_mt_settarget` is not called correctly. Duplicate macro definitions should be watched in compiler warnings.

## Test/Build Signals
Compile with MT ASE enabled, test VPE/TC target selection, and run fork/yield/enable-disable flows on MT-capable simulation or hardware.
