# Research: sources/valgrind/none/tests/x86/xadd.c

## Purpose
This small regression test validates the rare register-to-register form of the x86 `xadd` exchange-and-add instruction. It is explicitly not a race test; it checks instruction decoding and register dataflow for a form compilers rarely generate.

## Important APIs/Data Structures
The main API-like artifact is the `XADD_R_R(_addr,_lval)` macro. On `__i386__` or `__x86_64__`, it emits `xadd %1, %0` using tied register input/output constraints so both operands are registers. The macro clobbers `flags`.

Platform selection is local: predefined compiler macros set `PLAT_x86_linux` or `PLAT_amd64_linux`, and unsupported architectures fail at preprocessing time.

## Control Flow
`main()` initializes `long d = 20` and `long s = 2`, executes `XADD_R_R(s, d)`, then computes `xadd_r_r_res = s + d`. Correct `xadd` behavior leaves the two registers containing exchanged/add-derived values whose sum is `42`. The test asserts that result, prints `success` or `failure`, and returns the computed value.

## Dependencies
The file includes `config.h`, `<stdio.h>`, and `<assert.h>`. It depends on GCC-compatible inline assembly and x86 or amd64 compilation. Non-x86 targets deliberately hit `#error "Unsupported architecture"`.

## Integration Points
This file belongs to the `none/tests/x86` regression suite and complements the corresponding amd64 test variant. It supplies a minimal executable whose stdout and assertion behavior can be checked by the Valgrind harness.

## Risks
The program returns `42` on success rather than zero, so the surrounding `.vgtest` expectations must account for that return code. The operand name `_addr` is misleading because the macro uses register operands only. The `"flags"` clobber spelling relies on compiler support; some inline-assembly dialects prefer `"cc"`.

## Test/Build Signals
The visible success signal is stdout `success` and no assertion failure. A wrong `xadd` implementation changes the computed sum, causing either the assertion to abort or stdout `failure`.
