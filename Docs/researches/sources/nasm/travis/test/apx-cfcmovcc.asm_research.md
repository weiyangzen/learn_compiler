# Research: sources/nasm/travis/test/apx-cfcmovcc.asm

## Purpose
This fixture validates APX `CFCMOVcc` conditional flag-consuming move encodings in 64-bit mode. It covers the condition-code family `cfcmovb`, `cfcmovbe`, `cfcmovl`, `cfcmovle`, `cfcmovnb`, `cfcmovnbe`, `cfcmovnl`, `cfcmovnle`, `cfcmovno`, `cfcmovnp`, `cfcmovns`, `cfcmovnz`, `cfcmovo`, `cfcmovp`, `cfcmovs`, and `cfcmovz`.

## Important APIs/Data Structures
The `%macro testcase 2` macro is the core structure: in `BIN` mode it emits the expected bytes with `db`, and in `SRC` mode it emits the instruction. Each row pairs one EVEX byte sequence with one APX mnemonic form. The matrix uses general registers, memory operands, EGPRs such as `r26`, and three-operand forms like `cfcmovb rax, rcx, [rdx]`.

## Control Flow
There is no runtime flow. Preprocessor control selects source or reference expansion. Within each condition-code section the file covers register destination from memory, register-to-register, memory destination, three-operand destination/source/memory forms, and the same shapes with APX extended registers or memory bases.

## Dependencies
The file depends on NASM's APX instruction tables, EVEX prefix emission, EGPR register names, 16-, 32-, and 64-bit operand-size selection, and 64-bit mode addressing. It has no include dependency.

## Integration Points
The paired JSON descriptor registers this as the `apx-cfcmovcc` binary test. The test harness assembles the same file twice, once for source instructions and once for literal bytes, then compares the resulting binaries.

## Risks
The main risk is condition-code nibble drift across nearly identical sections. Three-operand APX forms also make operand-order bugs likely: destination, false-source, and memory/register source positions must map to the expected EVEX fields. EGPR encodings for `r26` and width changes are additional high-risk areas.

## Test/Build Signals
The expected pass signal is byte-for-byte equality between the `-DSRC` and `-DBIN` outputs at `-O0`. Parser errors, invalid operand diagnostics, or mismatched bytes identify regressions in `CFCMOVcc` syntax or encoding.
