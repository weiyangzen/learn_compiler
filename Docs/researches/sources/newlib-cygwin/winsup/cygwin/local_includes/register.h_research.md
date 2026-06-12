# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/register.h

Purpose: Defines architecture-neutral register-name macros for accessing instruction pointer, stack pointer, frame pointer, return register, and ucontext-link register in Windows `CONTEXT` and POSIX `mcontext` structures.

Important APIs/data structures: On `__x86_64__`, `_CX_instPtr`, `_CX_stackPtr`, and `_CX_framePtr` map to `Rip`, `Rsp`, and `Rbp`; `_MC_retReg`, `_MC_instPtr`, `_MC_stackPtr`, and `_MC_uclinkReg` map to `rax`, `rip`, `rsp`, and callee-saved `rbx`. On `__aarch64__`, the equivalents map to `Pc`, `Sp`, `Fp`, `x0`, `pc`, `sp`, and callee-saved `x19`.

Control flow: There is no runtime flow. The header enforces supported architecture selection at compile time and emits `#error` for unimplemented targets.

Dependencies: Depends on target preprocessor macros and the register field names used by the platform `CONTEXT` and mcontext definitions.

Integration points: Exception handling, signal delivery, context switching, `ucontext`, setjmp/longjmp-like code, and thread startup can use these macros to avoid per-architecture spelling throughout the codebase.

Risks: Wrong callee-saved register selection for `_MC_uclinkReg` can break context restoration. New architectures must define both `CONTEXT` and mcontext mappings consistently. Field names must match the Windows and Cygwin ABI headers for each target.

Test/build signals: Build on x86_64 and aarch64 should compile users of these macros. Architecture bring-up should include signal/context tests that inspect instruction pointer, stack pointer, return register, and `uc_link` preservation.
