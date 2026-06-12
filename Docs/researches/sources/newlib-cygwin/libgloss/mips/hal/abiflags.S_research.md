# Research: sources/newlib-cygwin/libgloss/mips/hal/abiflags.S

## Purpose
Assembly constants describing the layout and values of the `.MIPS.abiflags` structure consumed by HAL startup.

## Important APIs/data structures
Defines register-size values, ASE bit masks, ISA extension values, GNU FP ABI values, MSA ABI value, and structure offsets such as `ABIFlags_isa_level`, `ABIFlags_cpr1_size`, `ABIFlags_fp_abi`, and `ABIFlags_ases`.

## Control flow
No executable control flow. The `.struct` directives define byte offsets used by `hal/crt0.S` when reading ABI metadata from linked objects.

## Dependencies
None beyond assembler preprocessing.

## Integration points
Included by `hal/crt0.S` to decide CP0 Status bits for FPU, DSP/MDMX, MSA, and 64-bit addressing.

## Risks
Offsets must match the ELF `.MIPS.abiflags` ABI exactly. Stale ASE or FP constants can make startup enable the wrong coprocessor state or skip required features.

## Test/build signals
Validation is assembly of `crt0.S` and inspection of generated code against known `.MIPS.abiflags` records. Runtime signals include correct hard-float, MSA, and DSP enablement.
