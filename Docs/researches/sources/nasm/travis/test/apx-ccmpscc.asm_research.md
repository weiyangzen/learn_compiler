# Research: sources/nasm/travis/test/apx-ccmpscc.asm

## Purpose
This NASM 64-bit binary fixture validates APX `CCMPscc` conditional compare encodings. It is a generated-style matrix of source instructions and their expected byte sequences for all condition-code forms present in the file: `ccmpb`, `ccmpbe`, `ccmpf`, `ccmpl`, `ccmple`, `ccmpnb`, `ccmpnbe`, `ccmpnl`, `ccmpnle`, `ccmpno`, `ccmpns`, `ccmpnz`, `ccmpo`, `ccmps`, `ccmpt`, and `ccmpz`.

## Important APIs/Data Structures
The only local API is `%macro testcase 2`. Argument one is a byte-list literal emitted with `db` when `BIN` is defined; argument two is the assembly source emitted when `SRC` is defined. The data structure is the repeated tuple `{expected bytes}, {instruction}`. The file also depends on APX-specific NASM syntax such as `{dfv=}`, `{dfv=cf,zf,sf,of}`, EGPR operands like `r26`, and APX EVEX encodings.

## Control Flow
Assembly-time control is controlled entirely by preprocessor defines. In `SRC` mode each `testcase` expands to the instruction under test. In `BIN` mode each `testcase` expands to the expected bytes. The sections repeat a condition mnemonic and cover register or memory operands, memory or register operand order, immediate forms, operand widths from byte through qword, base register `rdx`, and APX extended register `r26`.

## Dependencies
The file depends on NASM's macro preprocessor, `bits 64`, APX parser support, condition-code aliases, default flag-value syntax, and exact EVEX prefix construction. It has no includes.

## Integration Points
The paired JSON descriptor runs this file twice: `-DSRC` to assemble source into a binary target and `-DBIN` to assemble the reference byte stream. The test harness compares those outputs and treats this file as the source side for `apx-ccmpscc`.

## Risks
The matrix is large and repetitive, so a single copied prefix byte can hide a systematic error. The most fragile areas are EVEX byte fields for condition code and `{dfv=...}`, operand-size selection for sign-extended immediates, direction-sensitive register/memory forms, and EGPR addressing with `r26`.

## Test/Build Signals
The relevant signal is binary equality between `apx-ccmpscc.bin` built from `-O0 -DSRC` and the `-O0 -DBIN` reference expansion. A failure indicates either parser rejection, a changed encoding choice, or a stale literal byte sequence.
