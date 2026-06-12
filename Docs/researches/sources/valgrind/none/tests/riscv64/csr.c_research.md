# Research: sources/valgrind/none/tests/riscv64/csr.c

## Purpose
This RV64Zicsr test validates control-and-status register operations that interact with floating-point status registers.

## Important APIs/data structures
The file includes `testinst.h` and uses `TESTINST_1_1_CSR`. `test_csr64_shared()` covers CSR targets `fflags`, `frm`, and `fcsr` with different source/destination registers and initial values.

## Control flow
`main()` calls `test_csr64_shared()`. The test runs `csrrw`, `csrrs`, and `csrrc` cases over the floating CSR fields. Immediate CSR forms `csrrwi`, `csrrsi`, and `csrrci` are explicitly noted as not currently handled.

## Dependencies
It depends on RV64 assembler support for Zicsr and on floating-point CSR availability. The macro harness manages CSR setup, register movement, and output formatting.

## Integration points
The source exercises Valgrind's RV64 CSR decoding and state updates, especially the interaction between `fflags`, `frm`, and aggregate `fcsr`.

## Risks
Reserved rounding-mode bits and masked writes can be architecture-sensitive. Zero destination or zero source register cases are important because CSR read/write side effects differ.

## Test/build signals
Success is deterministic CSR macro output matching `csr.stdout.exp`. Output mismatches indicate CSR masking, side-effect, or register-result regressions.
