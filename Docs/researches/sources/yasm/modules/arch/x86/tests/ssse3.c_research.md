# Research: sources/yasm/modules/arch/x86/tests/ssse3.c

## Purpose
This C helper is a functional oracle for SSSE3 instruction tests. It computes scalar reference results for SSSE3 operations and compares them with generated MMX/XMM implementations over randomized inputs.

## Important APIs/Data Structures
The key macro is `CHECK_FUNCTION`, which copies randomized input buffers, runs the C reference routine and the assembly-backed routine, then compares the results with `memcmp` and `assert`. Reference functions include test_pabsb_c, test_pabsw_c, test_pabsd_c, test_psignb_c, test_psignw_c, test_psignd_c, test_phaddw_c, test_phaddsw_c, test_phaddd_c, test_phsubw_c, and more. The `SAT` macro implements signed 16-bit saturation.

## Control Flow
`main` allocates 16-byte source and destination buffers, reads an iteration count from `argv[1]`, and repeatedly runs `CHECK_FUNCTIONS` for instruction, pabsb, pabsd, pabsw, palignr, phaddd, phaddsw, phaddw, phsubd, phsubsw, phsubw, pmaddubsw, pmulhrsw, pshufb, psignb, psignd, psignw. Each checked instruction is tested in both MMX-width and XMM-width modes.

## Dependencies
The file depends on standard C headers `assert.h`, `stdlib.h`, and `string.h`, plus external functions named by `test_<instruction>_mmx` and `test_<instruction>_xmm`. Those external functions are expected to come from the assembled SSSE3 test objects.

## Integration Points
It complements `ssse3.asm`: the assembly file validates encoding, while this helper can validate runtime semantics for the same instruction family when linked with generated routines.

## Risks
Random input without an explicit seed can make failures harder to minimize. `main` assumes `argv[1]` exists and that allocations succeed. Signed overflow or type-punning behavior in scalar references should be treated carefully when used as a strict oracle.

## Test/Build Signals
Successful execution exits without failed assertions after the requested iteration count. Build signals include successful linkage against all `test_<instruction>_mmx` and `test_<instruction>_xmm` symbols.
