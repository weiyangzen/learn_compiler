# Research: sources/newlib-cygwin/newlib/libc/machine/arc64/sys/asm.h

Purpose: Defines shared ARC64 assembly macros for pointer-size operations, constants, and function symbol declarations.

Important APIs/data structures: Provides `ST64`, `LD64`, `MOVP`, `LSRP`, `ADDP`, `SUBP`, `REG_SZ`, `REG_ST`, `REG_LD`, `NULL_32DT_1`, `NULL_32DT_2`, `ENTRY`, `FUNC`, and `ENDFUNC`.

Control flow: No runtime control flow. The header selects macro definitions at preprocessing time based on `__ARC64_ARCH32__` versus `__ARC64_ARCH64__`, and errors out if neither is present.

Dependencies: Relies on compiler-provided ARC64 ABI macros.

Integration points: Included by ARC64 assembly files in this work item for consistent symbol metadata and pointer-width abstraction.

Risks: Any macro error propagates across all ARC64 machine assembly; the explicit `#error` makes unsupported compiler modes fail early.

Test/build signals: Assemble all ARC64 files in ARCH32 and ARCH64 modes and inspect exported symbol sizes/types when debugging toolchain issues.
