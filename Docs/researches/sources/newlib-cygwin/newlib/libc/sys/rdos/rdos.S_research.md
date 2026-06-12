# Research: sources/newlib-cygwin/newlib/libc/sys/rdos/rdos.S

## Purpose
This assembly file supplies trap or port I/O helper glue for the target Newlib system port. It defines architecture-level symbols that C code cannot express directly, such as reset/start entry points, trap-call bridges, stack setup, or byte I/O instructions.

## Important APIs/Data Structures
Visible exported/entry labels and symbols are:
- `RdosSwapShort`
- `RdosSwapLong`
- `LocalToNetworkLong`
- `NetworkToLocalLong`
- `RdosGetThreadHandle`
- `RdosGetThreadState`
- `rgtsFail`
- `rgtsDone`
- `RdosSuspendThread`
- `rsfFail`
- `rsfDone`
- `RdosExec`
- `RdosSpawn`
- `rsFail`
- `rsDone`
- `RdosCpuReset`
- `RdosGetVersion`
- `RdosAllocateMem`
- `RdosFreeMem`
- `RdosAppDebug`
- ... plus 364 more visible entries in the file.

Visible preprocessor definitions are:
- No preprocessor constants are defined in this file.

## Control Flow
Control flow is linear assembly around exported labels. Startup files set registers or stack state and transfer into C runtime or application entry points; trap bridge files package arguments according to the target calling convention, execute the software interrupt/trap instruction, then return to the C wrapper. Port I/O helpers perform small instruction sequences around special or memory-mapped I/O access.

## Dependencies
Visible includes are `"user.def"`. These are compile-time dependencies; only files in this work item were inspected for this report. It also depends on the assembler syntax and calling convention for the target target. Symbols referenced but not defined here are link-time integration points.

## Integration Points
C syscall wrappers and startup code integrate with this file through the exported labels listed above. The target linker script and C runtime expect startup labels or trap labels to have exact names and calling conventions.

## Risks
- Register save/restore mistakes can corrupt caller state across syscall or startup boundaries.
- Entry symbol naming is ABI-sensitive; changing leading underscores or global labels breaks linkage.
- Startup code has little safety net: stack, data, bss, and constructor sequencing errors generally surface as early boot failures.

## Test/Build Signals
Build signals include successful assembly for the target triple and link tests that resolve the exported labels from the C wrappers or runtime. Runtime or simulator smoke tests should exercise process startup and at least one syscall path that crosses the trap bridge.
