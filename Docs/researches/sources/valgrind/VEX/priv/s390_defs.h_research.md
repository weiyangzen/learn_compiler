# Research: sources/valgrind/VEX/priv/s390_defs.h

## Purpose
`s390_defs.h` defines shared S390 semantic constants used by VEX's S390 front-end and support code. It captures condition-code encodings, binary and decimal floating-point rounding encodings, PFPO function codes, and the maximum mnemonic width used by the disassembler.

## Important APIs/Data Structures
- `s390_cc_t` enumerates S390 branch condition masks from `S390_CC_NEVER` through `S390_CC_ALWAYS`.
- `s390_cc_invert` maps a condition to its inverse by subtracting from `S390_CC_ALWAYS`.
- `s390_bfp_round_t` defines BFP rounding modes encoded in instruction `m3` fields.
- `s390_fpc_bfp_round_t` defines BFP rounding modes encoded in FPC bits.
- `s390_dfp_round_t` and `s390_fpc_dfp_round_t` define decimal floating-point rounding encodings.
- `s390_pfpo_function_t` defines PFPO conversion function codes.
- `S390_MAX_MNEMONIC_LEN` is set to 9.

## Control Flow
The only executable logic is the inline `s390_cc_invert` helper. All other content is enum and macro data consumed by decoders, helpers, or printers.

## Dependencies
The header is self-contained and does not include other files. Consumers provide any needed base types through their own includes.

## Integration Points
S390 guest translation code can use these enums when decoding branch masks, floating-point controls, and PFPO operations. `objdump/s390-dis.c` uses `S390_MAX_MNEMONIC_LEN` when padding mnemonics. Emulation warning strings in `main_main.c` refer to S390 floating-point and facility failures that align with these semantic categories.

## Risks
Condition-code inversion depends on the enum values exactly matching hardware mask encodings. Rounding and PFPO values must remain synchronized with S390 Principles of Operation encodings and helper implementations. Increasing mnemonic length requires checking the static disassembler buffer and formatting behavior.

## Test/Build Signals
Test signals include branch condition inversion tests, decoder tests for BFP/DFP rounding mode fields, PFPO helper validation for supported and invalid function codes, and disassembler formatting tests for longest mnemonics.
