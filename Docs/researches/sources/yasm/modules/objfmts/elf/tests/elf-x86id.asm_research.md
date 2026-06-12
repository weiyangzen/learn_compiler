# Research: sources/yasm/modules/objfmts/elf/tests/elf-x86id.asm

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_b33fe8de4ab0_0001: lines 1-22686
- chunk_4b9811b767b1_0002: lines 22687-26132

## Synthesized Findings

### chunk_b33fe8de4ab0_0001 lines 1-22686

# Chunk Research: chunk_b33fe8de4ab0_0001

Source: `sources/yasm/modules/objfmts/elf/tests/elf-x86id.asm`
Line range: 1-22686

## Scope

This chunk covers the first 22,686 lines of a generated NASM-compatible assembly fixture. The file comment says it was generated from `x86id.c` by GCC 3.2.3 with Intel syntax and then adjusted for NASM syntax. The file is under Yasm's ELF object-format tests, so its purpose is to exercise the assembler/linker handling of a large generated x86 instruction parser as an assembly input, with `elf-x86id.hex` likely providing expected output for the whole file.

The chunk contains:

- All visible external declarations used by this generated object.
- `cpu_enabled` in `.data`, initialized to `-1`.
- A large set of `.rodata` x86 instruction descriptor tables for many opcode families.
- The complete local helper `x86_new_jmp`.
- The complete exported function `yasm_x86__parse_insn`.
- The complete exported function `yasm_x86__parse_cpu`.
- The beginning of exported `yasm_x86__parse_check_id`; that function continues past line 22686, so its final behavior is not fully visible in this chunk.

## Data And Descriptor Tables

The top of the chunk is dominated by static instruction metadata. The tables are laid out as repeated 28-byte records: feature flags, opcode/control words, byte fields, operand count/type fields, and per-operand descriptors. Important visible table symbols include `not64_insn`, `onebyte_insn`, `twobyte_insn`, `threebyte_insn`, memory variants, and large opcode-family tables such as `mov_insn`, `push_insn`, `pop_insn`, `arith_insn`, `jmp_insn`, `jcc_insn`, `fldstp_insn`, `cmovcc_insn`, SSE/MMX tables, 3DNow/Cyrix tables, and `xbts_insn`.

Two size lookup tables are visible:

- `size_lookup.0` maps encoded size indexes to byte-sized values including 8, 16, 32, 64, 80, and 128-ish encoded as `-128`.
- `size_lookup.1` maps encoded size indexes to integer byte counts `0, 1, 2, 4, 8, 10, 16, 0`.

String constants provide internal-error, user-error, and warning text, including invalid operand conversion/type, size mismatch, invalid opcode/operand combinations, unknown operand actions, unknown CPU identifiers, and 64-bit-mode diagnostics.

## APIs And Entry Points

- `x86_new_jmp` is a local helper that builds jump bytecode from a selected instruction descriptor and parsed operands. It is not marked global.
- `yasm_x86__parse_insn` is exported and converts an already-selected instruction descriptor plus operand list into a bytecode instruction object.
- `yasm_x86__parse_cpu` is exported and parses CPU feature strings, mutating `cpu_enabled`.
- `yasm_x86__parse_check_id` is exported and starts a large generated recognizer for identifiers: instructions, registers, prefixes, and 64-bit validity checks. Only its first portion is present in this chunk.

The generated calling convention is 32-bit cdecl-style: arguments are read from `[ebp+...]`, callee-saved `ebx/esi/edi` are saved where needed, and return values are in `eax`.

## `x86_new_jmp` Control Flow

`x86_new_jmp` validates that its operand form is a target expression, otherwise it calls `yasm_internal_error_` with `invalid operand conversion`. For a relative jump operand mode, it builds a derived expression by copying and wrapping expression nodes through `yasm_expr_copy`, `yasm_expr_expr`, and `yasm_expr_new`. Otherwise it reuses the operand expression pointer directly.

It creates a synthetic local label named `$` through `yasm_symrec_define_label`, then selects jump opcode bytes from the descriptor table according to operand/address mode flags. It handles 1-byte, 2-byte, and longer opcode forms, mode-specific sizes, and optional displacement-size lookup. It loops across descriptor alternatives while filtering by:

- `yasm_x86_LTX_mode_bits` for 64-bit-only and not-64-bit flags.
- `cpu_enabled` feature flags.
- operand count and operand descriptor classes.
- opcode bytes and postponed opcode bytes stored in descriptor fields.

The function finishes by calling `yasm_x86__bc_new_jmp` with a stack-local bytecode descriptor block. It returns whatever that constructor returns.

## `yasm_x86__parse_insn` Control Flow

`yasm_x86__parse_insn` is a descriptor matcher and bytecode constructor. It extracts a descriptor count and descriptor pointer from the first argument, then iterates fixed-size 28-byte descriptor records until a compatible encoding is found.

For each descriptor it filters on:

- 64-bit mode restrictions via feature bits `16777216` and `33554432`.
- enabled CPU feature mask in `cpu_enabled`.
- operand count at descriptor byte offset `+14`.
- actual parsed operand chain pointed to by the operand-list argument.

Operand matching uses a computed jump table `.L140` keyed by the low 5 bits of each operand descriptor. The visible cases distinguish register operands, effective-address operands, immediate/expression operands, memory-only operands, far targets, size-qualified operands, and jump targets. The matcher checks parsed operand type tags stored at `[edi+4]` and payloads at `[edi+8]`.

When a match is found, the function executes operand actions encoded in the descriptor:

- Gets displacement expressions with `yasm_ea_get_disp` and checks expression content with `yasm_expr__contains`.
- Resolves register size with `yasm_x86__get_reg_size`.
- Builds immediate expressions with `yasm_intnum_new_uint`, `yasm_expr_int`, and `yasm_expr_new`.
- Converts registers to effective addresses through `yasm_x86__ea_new_reg`.
- Marks effective addresses as displacement-only through `yasm_x86__ea_set_disponly`.
- Builds immediate effective-address operands through `yasm_x86__ea_new_imm`.
- Derives REX/register extension bits through `yasm_x86__set_rex_from_reg`.
- Deletes rejected effective addresses or expressions through `yasm_ea_delete` and `yasm_expr_delete`.
- Frees a failed temporary operand through `yasm_xfree`.

User-facing failures report through `yasm__error`, chiefly for invalid opcode/operand combinations. Internal malformed generated-state paths call `yasm_internal_error_`, using source references to `./modules/arch/x86/x86id.re`. Successful instruction construction ends in `yasm_x86__bc_new_insn`.

If the selected descriptor is a jump form, `yasm_x86__parse_insn` delegates to `x86_new_jmp` instead of constructing a normal instruction.

## `yasm_x86__parse_cpu` Control Flow And State

`yasm_x86__parse_cpu` parses a CPU identifier string with a generated byte-by-byte decision tree. It starts from the first character, dispatches through jump table `.L339`, then follows case-insensitive character tests for known CPU names and feature toggles.

The function mutates global `cpu_enabled` directly. Visible effects include:

- Assigning broad CPU baseline masks for names such as 8086/186/286/386/486/586/686-style families and Athlon/Pentium-family strings.
- Enabling feature bits with `or DWORD [cpu_enabled], ...`.
- Disabling feature bits with `and DWORD [cpu_enabled], negative-mask`.
- Accepting both uppercase and lowercase forms for most names.
- Accepting some suffix families such as `-64`, `III`, `IV`, and `Pro`-like branches.

Unknown or partially matched strings call `yasm__warning` with `unrecognized CPU identifier \`s'`, passing the original identifier and the failure position. The function then returns without aborting assembly.

## `yasm_x86__parse_check_id` Partial Control Flow

`yasm_x86__parse_check_id` begins at line 9127 and continues beyond this chunk. The visible portion initializes:

- `edi` as an output structure/result pointer.
- `ecx` as the current identifier cursor.
- `esi` as a diagnostic/location pointer.
- `ebx` as the original identifier base.

It dispatches on the first character through jump table `.L1000`, then continues through many nested jump tables and byte comparisons. The generated trie recognizes instruction names, registers, segment registers, prefixes, and variants. Visible assignments set `[edi]`, `[edi+4]`, and sometimes `[edi+8]` to descriptor-table addresses and encoded instruction IDs. Many successful paths jump to shared finalization labels such as `.L9136`, `.L9130`, `.L9186`, `.L8699`, `.L8700`, `.L8695`, and `.L8696`, most of which are outside the line range.

The visible recognizer references many descriptor tables declared earlier in the chunk, for example `twobyte_insn`, `twobytemem_insn`, `fxch_insn`, `fcom2_insn`, `fst_insn`, `bittest_insn`, `bsfr_insn`, `bswap_insn`, `bound_insn`, and `aadm_insn`. It also emits 64-bit-mode warnings/errors in visible paths:

- `LC16`: segment register ignored in 64-bit mode.
- `LC18`: cannot override address size to 16 bits in 64-bit mode.
- Other 64-bit diagnostic strings are declared here and likely used later or in paths not fully visible.

The chunk ends inside the recognizer while parsing another identifier branch, so return paths, default failure paths, and complete classification semantics are unresolved.

## Dependencies

External APIs declared at the top of the file and used in this chunk are:

- Diagnostics: `yasm_internal_error_`, `yasm__error`, `yasm__warning`.
- Expressions and integers: `yasm_expr_copy`, `yasm_expr_expr`, `yasm_expr_new`, `yasm_expr_int`, `yasm_expr_delete`, `yasm_expr__contains`, `yasm_intnum_new_uint`.
- Symbols: `yasm_symrec_define_label`.
- x86 mode/state: `yasm_x86_LTX_mode_bits`, `yasm_x86__get_reg_size`, `yasm_x86__set_rex_from_reg`.
- Effective addresses: `yasm_ea_get_disp`, `yasm_ea_delete`, `yasm_x86__ea_new_reg`, `yasm_x86__ea_set_disponly`, `yasm_x86__ea_new_imm`.
- Bytecode construction: `yasm_x86__bc_new_jmp`, `yasm_x86__bc_new_insn`.
- Memory: `yasm_xfree`.

The assembly depends on NASM/Yasm Intel syntax, 32-bit x86 code generation conventions, ELF sections, computed jump tables in `.rodata`, and relocation handling for many local labels and external function references.

## State And Side Effects

- `cpu_enabled` is the central mutable global state. It is initialized to all bits set and updated by `yasm_x86__parse_cpu`; instruction parsing reads it as a feature gate.
- `yasm_x86_LTX_mode_bits` is global mode state read by all parser paths to distinguish 16/32/64-bit legality and encoding choices.
- `yasm_x86__parse_insn` and `x86_new_jmp` build bytecode objects and may allocate or free expression/effective-address helper objects while doing so.
- `yasm_x86__parse_check_id` writes classification results into the caller-provided output record at `edi`.
- Diagnostics are emitted through Yasm's warning/error/internal-error APIs, not by direct I/O.

## Risks And Fragility

- The file is generated, very large, and label-heavy. Manual edits are high risk because many local labels and jump-table entries must stay synchronized.
- The parser relies on hard-coded structure offsets such as descriptor bytes at `+8`, `+14`, operand descriptors at `+16+index*4`, operand type at `[edi+4]`, and operand payload at `[edi+8]`. Any C-structure layout drift would invalidate the generated assembly.
- Computed jumps into `.rodata` tables (`jmp DWORD [.L140+eax*4]`, `.L339`, `.L1000`, and many others) are sensitive to assembler relocation behavior. This is likely why the file exists as an ELF object-format regression fixture.
- `cpu_enabled` mutation is global and not restored by `parse_cpu`; test ordering or repeated parser invocations can affect later instruction availability.
- Some paths call `yasm_internal_error_` for states that should be unreachable if the generated tables and parser agree. Corruption or a mismatched generator/runtime pair would turn user input into internal errors.
- Memory ownership is delicate in operand conversion paths. Rejected temporary effective addresses are freed in some error paths, while existing expression/effective-address payloads may be deleted when consumed by conversion actions.
- The chunk boundary cuts through `yasm_x86__parse_check_id`, leaving several visible jumps to labels outside the requested range. The partial function cannot be validated alone.

## Unresolved Cross-Chunk References

- `yasm_x86__parse_check_id` continues after line 22686. Its completion, return value semantics, and final error/default paths are outside this chunk.
- Shared labels referenced in this chunk but not defined before line 22686 include important finalization/error labels such as `.L999`, `.L1005`, `.L8702`, `.L9136`, `.L9130`, `.L9186`, `.L8699`, `.L8700`, `.L8695`, `.L8696`, `.L9187`, `.L9215`, and related generated labels.
- Later identifier branches may reference descriptor tables declared in this chunk, so the meaning of many table entries is only fully recoverable by reading the continuation.
- The test's expected ELF output and build invocation are outside this line range, as are any final symbols emitted after the truncated recognizer.


### chunk_4b9811b767b1_0002 lines 22687-26132

# Chunk Research: chunk_4b9811b767b1_0002

Source path: `sources/yasm/modules/objfmts/elf/tests/elf-x86id.asm`
Line range: 22687-26132

## Scope

This chunk is the final slice of the generated NASM-compatible assembly file `elf-x86id.asm`. It starts in the middle of `yasm_x86__parse_check_id` and continues through the function epilogue and file trailer. The function itself begins before this range at line 9127, so this chunk is not independently callable; it contains late dispatch arms, embedded jump tables, shared success and warning/error funnels, and the final `ret`.

The visible code recognizes many x86 instruction/register identifier suffixes by walking a NUL-terminated input string one byte at a time in `ecx`. Successful recognitions write a descriptor pointer or small identifier code into the output record at `edi`, usually with additional numeric encoding and feature/mode flags at `[edi+4]` and `[edi+8]`. Failed partial matches jump to shared scanner labels `.L999`/`.L1005`, which consume the remainder of the identifier and return zero.

## APIs And Entry Points

- The public symbol implemented by this function is `yasm_x86__parse_check_id`; the function prologue and initial top-level dispatch table are outside this chunk.
- This chunk exposes no new global symbols. All labels are local compiler-generated labels used by the surrounding function.
- The function's apparent calling convention, from the prologue outside the range, is:
  - `[ebp+8]` -> output descriptor/result slot, copied to `edi`.
  - `[ebp+12]` -> identifier string cursor, copied to `ecx` and `ebx`.
  - `[ebp+16]` -> parser or diagnostic context, copied to `esi`.
- The visible successful outputs use descriptor tables defined earlier in the file, including `farith_insn`, `farithp_insn`, `fiarith_insn`, `fildstp_insn`, `fldstp_insn`, `fldnstcw_insn`, `fstcw_insn`, `fstsw_insn`, `fnstsw_insn`, `fcmovcc_insn`, `fcom_insn`, `fcom2_insn`, `fbldstp_insn`, `ffree_insn`, `onebyte_insn`, `twobyte_insn`, `threebyte_insn`, `onebytemem_insn`, `twobytemem_insn`, `arith_insn`, `shift_insn`, `shlrd_insn`, `setcc_insn`, `ssess_insn`, `sseps_insn`, `ssessimm_insn`, `ssepsimm_insn`, `ldstmxcsr_insn`, `sldtmsw_insn`, `svdc_insn`, `cyrixsmm_insn`, `str_insn`, `f6_insn`, and `not64_insn`.
- Return values are funneled through shared labels:
  - `.L8696` sets `eax = 1`, for recognized instruction descriptors.
  - `.L8699` sets `eax = 3`, for recognized register-like small integer IDs.
  - `.L8700` sets `eax = 4`, for a recognized special/prefix-like code.
  - `.L8697` sets `eax = 5`, for another small identifier class.
  - `.L8702`/`.L1005` return `eax = 0`, for no recognized identifier or rejected 64-bit-only/invalid cases.
  - `.L9187` reports a 64-bit mode error, stores `not64_insn`, then returns the normal instruction-success code.

## Control Flow

The visible logic is a generated trie over instruction mnemonics. Each arm increments `ecx`, reads `BYTE [ecx]` into `dl`, compares against upper- and lowercase ASCII alternatives, and either continues matching, accepts the NUL terminator, or falls into the shared failure scanner. Optional suffixes are represented by tests where NUL selects one encoding and a following character such as `P`, `R`, `D`, `E`, or condition-code letters selects another.

The first part of the chunk continues floating-point instruction matching. It covers x87 arithmetic and memory forms, including `f*` families that map into `farith_insn`, `farithp_insn`, `fiarith_insn`, `fildstp_insn`, `fldstp_insn`, `fldnstcw_insn`, `fstcw_insn`, `fstsw_insn`, `fnstsw_insn`, `fbldstp_insn`, `ffree_insn`, and related descriptor encodings. Several paths distinguish non-pop and pop variants by accepting an optional `p`/`P` suffix, and reverse variants by accepting an optional `r`/`R` suffix.

The middle of the chunk switches from floating-point families into general x86, system, and SIMD recognizers. It includes jump-table dispatches for compact character classes and recognizes families using `onebyte_insn`, `twobyte_insn`, `threebyte_insn`, `arith_insn`, `shift_insn`, `shlrd_insn`, `sldtmsw_insn`, `cyrixsmm_insn`, `svdc_insn`, `str_insn`, `ldstmxcsr_insn`, SSE scalar/packed descriptor tables, and special register/instruction identifiers. Some paths check `yasm_x86_LTX_mode_bits` to decide whether a spelling is valid only outside 64-bit mode, valid only in 64-bit mode, or should produce a warning.

Two embedded read-only jump tables appear inside this chunk:

- `.L7863` indexes a range beginning at ASCII `L`/`l` and routes to sub-arms for shift/system/SIMD-like spellings.
- `.L7931` indexes a range beginning at ASCII `0` and routes decimal digit/register cases and selected uppercase/lowercase letters.
- `.L8375` and `.L8450` index condition-code spellings for `setcc` variants, sharing terminal labels that write `setcc_insn` encodings.

The final lines consolidate all outcomes. Recognized instructions usually write `[edi]`, `[edi+4]`, and sometimes `[edi+8]`, then jump to `.L8696`. Small recognized identifiers write only `[edi]` and jump to `.L8699`, `.L8700`, or `.L8697`. The epilogue at `.L926` restores `esp`, `ebx`, `esi`, and `edi`, then returns.

## State And Data Effects

- The primary mutable state is the caller-provided output area at `edi`.
  - `[edi]` receives either a pointer to an instruction descriptor table, a small numeric identifier, or `not64_insn`.
  - `[edi+4]` receives a generated numeric opcode/operand encoding for most instruction descriptors.
  - `[edi+8]` receives mode, CPU, operand, or feature flags through shared funnels such as `.L9136`, `.L9130`, `.L9151`, `.L9152`, `.L9153`, `.L9154`, `.L9186`, `.L9148`, `.L9141`, `.L9016`, `.L9024`, `.L9031`, `.L9078`, `.L8826`, and `.L8695`.
- The input cursor `ecx` is advanced destructively inside the function, but the original string pointer is preserved in `ebx` for diagnostics and for digit-derived outputs such as the `.L7911` register-number calculation.
- `eax` is the function return value. It is set only at the shared return funnels or failure path.
- The global `yasm_x86_LTX_mode_bits` is read to gate 64-bit-specific behavior. This chunk does not modify it.
- Diagnostic side effects are possible:
  - `yasm__warning` is called with `LC16`, `LC15`, or `LC13` for identifiers that are ignored, register-only, or instruction-only in 64-bit mode.
  - `yasm__error` is called with `LC14` for identifiers invalid in 64-bit mode; after that, the code writes a `not64_insn` descriptor so downstream handling can continue with an explicit invalid-in-64-bit placeholder.

## Dependencies

- The chunk depends on the `yasm_x86__parse_check_id` prologue, argument setup, top-level dispatch table, and many earlier local labels outside the requested range.
- Instruction descriptor tables and small static objects are defined earlier in this same assembly file. Their exact structure is not described in this chunk, but the visible stores assume the descriptor pointer and numeric fields have stable layouts understood by later Yasm parser code.
- External symbols used here include `yasm_x86_LTX_mode_bits`, `yasm__warning`, and `yasm__error`. The warning/error calls also depend on format strings `LC13`, `LC14`, `LC15`, and `LC16`, which are defined before the function.
- The generated numeric constants written to `[edi+4]` and `[edi+8]` depend on the original `x86id.c` generator/source semantics. This assembly file does not name those bitfields, so auditing their meaning requires the original C source or the instruction table generator.
- The code relies on NASM/Yasm section switching inside a function: `[section .rodata]` for jump tables, then `[section .text]` to resume executable code.

## Risks And Invariants

- The biggest invariant is exact string-trie behavior. A changed comparison, label target, or `inc ecx` can make a valid mnemonic fail, make an invalid spelling match, or change which suffix variant is selected.
- Case-insensitive handling is manual. Each accepted letter typically tests both ASCII uppercase and lowercase; missing one case would create a subtle parser asymmetry.
- The code treats any positive byte after an otherwise complete match as extra input and routes through `.L999`/`.L1005`. The signed byte tests assume the generated input domain and original GCC output; non-ASCII bytes may not behave like a locale-aware parser.
- Shared terminal labels are highly coupled. Many unrelated recognizers jump to labels such as `.L9136` or `.L9186` to fill `[edi+8]`; modifying one funnel affects all paths that share it.
- 64-bit mode checks deliberately split among warning-only, error-plus-placeholder, and outright rejection paths. Changing a jump to `.L9187`, `.L9214`, or `.L9215` would alter user-visible diagnostics and accepted instruction classes.
- Embedded jump table bounds must match the ASCII base subtraction. If table contents, base constants, or `cmp eax, <limit>` drift out of sync, dispatch can jump to the wrong local recognizer.
- This is generated test/source assembly from GCC 3.2.3 output. Hand editing is risky because labels are non-semantic and many empty labels are fall-through anchors for source-level cases.

## Unresolved Cross-Chunk References

- The requested range begins after a store to `[edi+4]` and a jump to `.L9136`; the source mnemonic branch that leads into line 22687 starts in the previous chunk.
- The top-level first-character dispatch table `.L1000`, the function prologue, and earlier local recognizer labels are outside this range.
- Failure labels `.L999` and `.L1005` are defined before this chunk but are used heavily here.
- Descriptor table definitions and string constants are earlier in the file; this chunk only references them.
- The original generated source `x86id.c` or table generator is needed to map every numeric encoding such as `14285313`, `16779264`, or `4096` back to named instruction metadata.
- The caller-side interpretation of return classes `0`, `1`, `3`, `4`, and `5` is outside this chunk and must be read in the parser code that calls `yasm_x86__parse_check_id`.

