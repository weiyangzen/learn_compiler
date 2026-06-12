# Research: sources/newlib-cygwin/winsup/cygwin/udis86/extern.h

## Purpose

`extern.h` declares the public udis86 API exposed by this copy of the library. It provides initialization, configuration, input setup, decode/disassemble entry points, syntax translation hooks, instruction-result accessors, operand classification helpers, user data accessors, immediate sign-extension support, assembly-buffer configuration, and symbol-resolution integration.

## Important APIs and Data Structures

- Initialization and configuration: `ud_init`, `ud_set_mode`, `ud_set_pc`, `ud_set_vendor`, `ud_set_syntax`, `ud_set_user_opaque_data`, and `ud_get_user_opaque_data`.
- Input configuration: `ud_set_input_hook`, `ud_set_input_buffer`, optional `ud_set_input_file`, `ud_input_skip`, and `ud_input_end`.
- Decode/disassemble entry points: `ud_decode` decodes one instruction and `ud_disassemble` decodes plus formats according to configured syntax.
- Syntax translators: `ud_translate_intel`, `ud_translate_att`, and `ud_lookup_mnemonic` are excluded under `__INSIDE_CYGWIN__`, reflecting a reduced API surface for internal Cygwin use.
- Result accessors: `ud_insn_asm`, `ud_insn_ptr`, `ud_insn_off`, `ud_insn_hex`, `ud_insn_len`, `ud_insn_opr`, and `ud_insn_mnemonic`.
- Operand helpers: `ud_opr_is_sreg`, `ud_opr_is_gpr`, and `ud_insn_sext_imm`.
- Output/symbol hooks: `ud_set_asm_buffer` supplies caller-owned assembly text storage, and `ud_set_sym_resolver` installs an address-to-symbol resolver callback.
- The API centers on `struct ud`, `struct ud_operand`, and `enum ud_mnemonic_code`, which are declared through included project headers.

## Control Flow

A typical caller initializes a `struct ud` with `ud_init`, configures decode mode and starting program counter, chooses an input source, optionally sets vendor and syntax preferences, then repeatedly calls `ud_decode` or `ud_disassemble` until `ud_input_end` reports exhaustion. After each decode, callers use the accessor functions to inspect assembly text, raw bytes, instruction offset, hex representation, decoded length, operands, and mnemonic.

When disassembly formatting is needed, the configured syntax callback and optional symbol resolver participate after decoding. When only structural instruction data is needed, callers can use `ud_decode` and read operands/mnemonics through the accessors without invoking a translator.

## Dependencies

- Includes `types.h`, which supplies `struct ud`, `struct ud_operand`, `enum ud_mnemonic_code`, fixed-width types, `size_t`, and conditionally `FILE`.
- Uses C linkage guards for C++ consumers.
- Several declarations are conditional on `__UD_STANDALONE__` or `__INSIDE_CYGWIN__`, so the exported ABI depends on build configuration.

## Integration Points

- `decode.c` implements `ud_decode`, one of the central declarations in this header.
- Input setup functions populate the same `struct ud` input fields that `decode.c` consumes.
- Syntax translation functions consume decode results populated by `ud_decode` and write assembly text retrievable through `ud_insn_asm`.
- Symbol resolution integrates formatted output with caller-provided address names and offsets.
- Cygwin integration can include this header internally while hiding standalone translator/mnemonic lookup APIs via `__INSIDE_CYGWIN__`.

## Risks

- Build-condition macros change public declarations. Code compiled with different `__UD_STANDALONE__` or `__INSIDE_CYGWIN__` settings may see different APIs.
- Callers must keep input buffers, assembly buffers, callbacks, and resolver function pointers valid for the duration expected by the decoder/disassembler.
- `ud_set_input_hook` callbacks must return `UD_EOI` at end-of-input and maintain any external state consistently; malformed callbacks can cause incorrect decode lengths or premature end-of-input.
- Accessor results are tied to the current `struct ud` state and can be overwritten by the next decode/disassemble call.

## Test/Build Signals

- Header compatibility can be checked by compiling C and C++ users that include `extern.h`, verifying the `extern "C"` guard and conditional declarations.
- API smoke tests should initialize a decoder, set buffer input, call `ud_decode`, inspect length/mnemonic/operands, call `ud_disassemble` with a syntax translator when available, and exercise `ud_input_end`.
- Build matrices should cover standalone and Cygwin-internal macro configurations because they expose different subsets of declarations.
