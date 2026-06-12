# Research: sources/nasm/disasm/disasm.h

## Purpose
`disasm.h` defines the public interface and shared prefix-state structures for the NASM disassembler implementation. It is the contract between the command-line driver, prefix parser, decoder, fallback byte emitter, and error stubs.

## Important APIs/Data Structures
- `INSN_MAX` is 32, sized to hold at least twice the maximum x86 instruction including a leading WAIT pseudo-prefix.
- `disasm(...)` decodes one instruction and formats it into a caller buffer.
- `eatbyte(...)` formats a single byte when a full instruction is unavailable.
- `enum rextype` classifies no prefix, REX, REX2, VEX/XOP, and EVEX.
- `struct rexfields` holds raw prefix value, decoded register-extension fields, map/pp/w/l fields, EVEX decorators, and NASM `REX_*` flags.
- `struct prefix_info` records legacy prefixes, selected operand/address sizes, segment override, WAIT/LOCK/REP, and the decoded `rexfields`.
- `fetch_safe` is the shared bounds-check macro used while reading instruction bytes.

## Control Flow
This header has no runtime control flow. It establishes the data passed from `parse_prefixes()` to `disasm.c` and the callable functions used by `ndisasm.c`.

## Dependencies
It includes `nasm.h`, `insnsi.h`, and `iflag.h`, so the interface exposes NASM's `insn`, opcode, register, operand flag, and instruction-feature concepts.

## Integration Points
`prefix.c` fills `prefix_info`; `disasm.c` consumes it and exposes `disasm()`/`eatbyte()`; `ndisasm.c` calls those functions; `diserror.c` implements `usage()` declared here for the standalone disassembler.

## Risks
`struct rexfields` is a central ABI between prefix parsing and template matching. Adding or changing fields requires corresponding updates in both `prefix.c` and `disasm.c`. `fetch_safe` assumes pointer arithmetic within a readable padded buffer; callers must satisfy that contract.

## Test/Build Signals
Compilation of all disassembler objects validates the shared declarations. Runtime coverage should include all `enum rextype` classes and prefix fields consumed in EVEX/VEX/REX matching.
