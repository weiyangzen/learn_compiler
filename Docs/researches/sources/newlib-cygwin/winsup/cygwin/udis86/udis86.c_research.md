# Research: sources/newlib-cygwin/winsup/cygwin/udis86/udis86.c

## Purpose
Implements the high-level udis86 API for initialization, single-instruction disassembly, input selection, output buffers, symbol resolution, and decoded-instruction accessors.

## Important APIs/data structures
Exports `ud_init`, `ud_disassemble`, mode/vendor/pc/syntax setters, `ud_insn_asm`, `ud_insn_off`, `ud_insn_hex`, `ud_insn_ptr`, `ud_insn_len`, `ud_insn_opr`, register predicate helpers, opaque-data accessors, `ud_set_asm_buffer`, `ud_set_sym_resolver`, `ud_insn_mnemonic`, input setters, `ud_input_skip`, and `ud_input_end`.

## Control flow
`ud_init` clears `struct ud` and installs defaults; `ud_disassemble` calls `ud_decode` and then the translator if present; input setters reset input state before installing a hook, buffer, or file.

## Dependencies
Includes Cygwin runtime headers, `udint.h`, `decode.h`, optional libc string/file support, and maps `sprintf` to `__small_sprintf` inside Cygwin.

## Integration points
`fastcwd.cc` uses this API to decode bounded `ntdll` instruction windows and calculate RIP-relative addresses.

## Risks
Caller-provided input buffers are trusted, `ud_insn_hex` truncates to its fixed buffer, and pc/length tracking must remain exact for RIP-relative consumers.

## Test/build signals
Build signal is Cygwin udis86 compilation; runtime signal includes `fastcwd` discovery and any known-byte disassembly tests.
