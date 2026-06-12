# Research: sources/valgrind/none/tests/mips32/vfp.c

## Purpose
This hard-float MIPS32 test exercises floating-point load and store instructions, including base-plus-offset and indexed FPU memory operations. It is named `vfp.c` but targets MIPS FPU behavior rather than ARM VFP; the goal is to validate Valgrind's translation of MIPS floating-point memory instructions across FPR modes and ISA revisions.

## Important APIs/Data Structures
- `mem[]` and `meml[]` hold raw single/double word patterns used by `lwc1`, `ldc1`, indexed loads, and unaligned indexed loads.
- `fs_f[]` and `fs_d[]` are float/double source arrays for store tests.
- `mem1[]` and `mem1f[]` are destination arrays whose contents are inspected after stores.
- Load macros include `TESTINSN5LOAD`, `TESTINSN5LOADw`, `TESTINSN6LOADw`, `TESTINSN6LOADd`, and `TESTINSN6LOADlu`.
- Store macros include `TESTINST1`, `TESTINST1a`, `TESTINST1b`, `TESTINST2`, and `TESTINST2a`.
- `TEST_FPU64` attempts a `cvt.l.s` instruction to confirm or trigger 64-bit FPR-mode behavior inside a guarded region.
- `handler`, `setjmp`, `signal`, and `SIGILL` support conditional probing for FPU64-only instructions.

## Control Flow
When `__mips_hard_float` is defined, `main` prints section headers and invokes macro-expanded inline assembly for `LDC1`, `LWC1`, and store operations `SDC1` and `SWC1`. On MIPS32 ISA revision 2 through 5, additional indexed instructions are tested: `LWXC1`, `LDXC1`, `SDXC1`, `SWXC1`, and, when 64-bit or `xx` FPR mode is usable, `LUXC1`/unaligned indexed store behavior. Each macro loads registers, executes one target instruction, moves the resulting FPR bits back to integer memory/registers, and prints a deterministic hex line.

## Dependencies
The file depends on `<setjmp.h>`, `<signal.h>`, `<stdint.h>`, `<stdio.h>`, `<stdlib.h>`, MIPS hard-float compiler macros, and GCC inline assembly. Indexed and unaligned FPU instructions are only assembled under specific `__mips`, `__mips_isa_rev`, and `__mips_fpr` conditions. Soft-float builds use a trivial `main`.

## Integration Points
The program integrates with Valgrind's MIPS32 none-test harness via stdout fixtures such as `vfp.stdout.exp-mips32r2-*`. The key Valgrind integration points are FPU register file width, load/store endianness, indexed address calculation, unaligned FPU access translation, and proper handling of unsupported instructions through compile-time or runtime guards.

## Risks
The test is highly sensitive to FPR mode (`32`, `64`, or `xx`) and ISA revision. Some macros print only selected words of a double result, so changing host endianness or data layout expectations affects the oracle. Because the assembly clobbers specific FPRs and GPRs, missing clobbers can cause compiler allocation bugs. The source uses repeated instruction cases intentionally; reducing them could weaken coverage of register/index combinations.

## Test/Build Signals
Passing output is a sequence of named sections (`LDC1`, `LWC1`, optional indexed sections, `SDC1`, `SWC1`, and optional `luxc1`) with exact hex values matching the selected expected file. Build failures indicate an unsupported MIPS FPU instruction for the selected flags. Runtime `SIGILL` handling is a signal that a guarded FPU64 feature is unavailable rather than a generic test crash.
