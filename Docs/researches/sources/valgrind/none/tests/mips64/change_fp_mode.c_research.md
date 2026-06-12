# Research: sources/valgrind/none/tests/mips64/change_fp_mode.c

## Purpose
This file tests MIPS hard-float register-mode behavior, especially changing between FP64/FR=1 and FP32/FR=0 mode through Linux `prctl`. It verifies that Valgrind observes the same floating-point register aliasing and transfer semantics as the kernel-reported mode.

## Important APIs/Data Structures
The active code is compiled only when `__mips_hard_float` is defined. It defines fallback constants for `PR_SET_FP_MODE` and `PR_GET_FP_MODE`. Global inputs `source64` and `source32` feed load, store, move-to-FPU, move-from-FPU, and conditional FP move tests. Macros `TEST_LD`, `TEST_ST32`, `TEST_ST64`, `TEST_MT`, `TEST_MF`, and `TEST_MOVE` wrap inline assembly and formatted output. `get_fp_mode()` infers FR mode by observing how `sdc1` stores paired FP registers. `fatal_error()` reports and exits. `test()` validates prctl mode against detected mode and emits the instruction observations.

## Control Flow
`main()` calls `test()` once. If the reported mode is FP64 (`fr_prctl == 1`), it switches to FP32 using `prctl(PR_SET_FP_MODE, 0)`, reruns the full test set, switches back to FP64 using `prctl(PR_SET_FP_MODE, 1)`, and runs the test set a third time. Inside `test()`, the instruction checks are skipped on MIPS ISA revision 6 and later.

## Dependencies
The file depends on `<elf.h>`, `<stdio.h>`, `<stdlib.h>`, `<sys/prctl.h>`, and `pub_core_basics.h` for `ULong`, `RegWord`, and `FMT_REGWORD`. It also depends on a Linux kernel and MIPS ABI that implement `PR_GET_FP_MODE`/`PR_SET_FP_MODE`, hard-float code generation, and assembler support for FP instructions such as `lwc1`, `ldc1`, `lwxc1`, `ldxc1`, `mtc1`, `dmtc1`, `mfc1`, `dmfc1`, `movn.s`, `movn.d`, `movz.s`, and `movz.d`.

## Integration Points
This is a Valgrind target-behavior test for MIPS FP register modeling. It connects the guest-visible kernel mode reported by `prctl` with actual guest FP register layout behavior, then checks Valgrind's implementation of FP loads, stores, register transfers, and conditional FP moves across mode changes.

## Risks
The test is sensitive to kernel support for FP mode switching; a failing `prctl` is treated as fatal. Inline assembly uses specific FP registers and assumes the compiler honors memory outputs and clobbers. Behavior differs by ISA revision and hard-float availability, so accidentally building with soft-float or MIPS R6 can reduce the test to a no-op or skip the key body.

## Test/Build Signals
Build success requires a hard-float MIPS toolchain and the Valgrind internal header path. Runtime success prints matching `fr_prctl` and `fr_detected` values and a stable sequence of FP instruction observations before and after any mode switch. I did not run it locally because it requires the target MIPS hard-float environment.
