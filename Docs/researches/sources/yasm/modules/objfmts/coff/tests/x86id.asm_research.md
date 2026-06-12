# Research: sources/yasm/modules/objfmts/coff/tests/x86id.asm

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_aed3439c74fd_0001: lines 1-22727
- chunk_67ae1f3e485e_0002: lines 22728-26132

## Synthesized Findings

### chunk_aed3439c74fd_0001 lines 1-22727

# Chunk Research: chunk_aed3439c74fd_0001

Source: `sources/yasm/modules/objfmts/coff/tests/x86id.asm`
Line range: 1-22727

## Scope

This chunk is the first 22,727 lines of a 26,132-line generated NASM-compatible assembly file. The header says it was generated from `x86id.c` by GCC 3.2.3 with Intel syntax and then adjusted for NASM compatibility. It is a COFF test fixture for Yasm's generated x86 instruction identification/parser logic.

The chunk contains:

- External declarations for Yasm helper APIs.
- One mutable global CPU feature mask, `cpu_enabled`.
- Large read-only instruction descriptor tables for many x86 instruction families.
- Complete local helper `x86_new_jmp`.
- Complete exported functions `yasm_x86__parse_insn` and `yasm_x86__parse_cpu`.
- The start and most of exported `yasm_x86__parse_check_id`, but not its end; line 22727 cuts inside a branch for `.L7130`.

## Data and Tables

`cpu_enabled` is a writable 32-bit global initialized to `-1`, meaning all CPU feature bits start enabled unless parsed CPU identifiers alter the mask. `yasm_x86__parse_insn` and `x86_new_jmp` read it to filter instruction forms. `yasm_x86__parse_cpu` mutates it with a mix of full assignments, bitwise ORs, and bit-clearing AND masks.

The `.rodata` section starts with many 28-byte instruction descriptor arrays. Labels include `not64_insn`, `onebyte_insn`, `twobyte_insn`, `threebyte_insn`, `onebytemem_insn`, `twobytemem_insn`, and many family-specific tables such as `mov_insn`, `arith_insn`, `call_insn`, `jmp_insn`, `jcc_insn`, floating point tables, MMX/SSE tables, 3DNow/Cyrix tables, and others. The generated code treats each descriptor as a fixed-width record stepped by `add ebx, 28`; fields are read at offsets such as `+0`, `+4`, `+8..+14`, and operand action words from `+16`.

`size_lookup.0` is an 8-byte operand-size lookup used by `x86_new_jmp`. `size_lookup.1` is a 32-bit lookup table used by `yasm_x86__parse_insn` to translate encoded operand-size bits into byte sizes. Several `.L...` jump tables implement generated lexer/parser state machines.

String constants include internal-error messages, user-facing diagnostics, and source location text `./modules/arch/x86/x86id.re`. Diagnostics visible in this chunk cover invalid operand conversions/types, invalid opcode/operand combinations, operand-size mismatch or omission, unknown operand actions, unknown CPU identifiers, and 64-bit-mode identifier warnings.

## APIs

Defined in this chunk:

- `x86_new_jmp` at line 6293: local helper that builds jump bytecode for branch-like instructions.
- `yasm_x86__parse_insn` at line 6569: exported instruction-form parser/bytecode builder.
- `yasm_x86__parse_cpu` at line 7506: exported CPU identifier parser that updates `cpu_enabled`.
- `yasm_x86__parse_check_id` at line 9127: exported identifier classifier/parser, but incomplete in this chunk.

External dependencies declared at lines 8-29:

- Error/reporting: `yasm_internal_error_`, `yasm__error`, `yasm__warning`.
- Expression/intnum: `yasm_expr_copy`, `yasm_expr_expr`, `yasm_expr_new`, `yasm_expr__contains`, `yasm_expr_int`, `yasm_expr_delete`, `yasm_intnum_new_uint`.
- Symbol/label: `yasm_symrec_define_label`.
- x86 architecture globals/helpers: `yasm_x86_LTX_mode_bits`, `yasm_x86__bc_new_jmp`, `yasm_x86__bc_new_insn`, `yasm_x86__get_reg_size`, `yasm_x86__ea_new_reg`, `yasm_x86__ea_set_disponly`, `yasm_x86__ea_new_imm`, `yasm_x86__set_rex_from_reg`.
- Effective-address helpers: `yasm_ea_get_disp`, `yasm_ea_delete`.
- Memory release: `yasm_xfree`.

## Control Flow

`x86_new_jmp` validates that the first operand has expression type `4`, creates or reuses a destination expression, defines a local `$` label with `yasm_symrec_define_label`, derives opcode bytes and operand/address size fields from the selected instruction descriptor, then scans candidate descriptor records to fill alternate short/near/far jump encodings. It respects 64-bit gating via descriptor bits and `yasm_x86_LTX_mode_bits`, and CPU gating via `cpu_enabled`. It finishes by calling `yasm_x86__bc_new_jmp` with a stack-built instruction/jump descriptor.

`yasm_x86__parse_insn` is a table-driven instruction matcher. It iterates through an instruction descriptor array, rejecting records whose mode bits, CPU feature mask, or operand count do not match. For each operand, a jump table keyed by low operand-type bits validates operand class and register/effective-address subtype, then size checks compare explicit operand size, inferred register size, and descriptor size bits through `size_lookup.1`. Target modifier validation follows through descriptor bits `0xE00`.

After a matching descriptor is found, `yasm_x86__parse_insn` either delegates jump construction to `x86_new_jmp` for branch descriptors or builds a normal instruction bytecode descriptor on the stack and calls `yasm_x86__bc_new_insn`. Operand action bits drive conversions: deleting consumed effective addresses or expressions, converting registers to EAs, marking displacement-only EAs, building immediates, setting ModRM/reg fields, setting REX bits in 64-bit mode, and attaching immediate expressions. Invalid user combinations call `yasm__error`; impossible generated-table cases call `yasm_internal_error_`.

`yasm_x86__parse_cpu` is a generated case-insensitive state machine over the CPU identifier string. It recognizes numeric x86 generations and named CPU/extension selectors such as AMD, Cyrix, MMX, SSE/SSE2, 3DNow, Athlon variants, and disable-style forms starting with `no...`. Successful paths mutate `cpu_enabled`; failed or trailing-character paths call `yasm__warning` with `LC12` and return. It does not allocate memory and returns through a simple epilogue.

`yasm_x86__parse_check_id` begins as another large generated state machine over an identifier string. It stores its first argument in `edi`, identifier pointer in `ecx`/`ebx`, and a third argument in `esi`. The visible body maps recognized identifiers to instruction descriptor table pointers and encoded IDs by writing through `edi` and `edi+4`, then jumps to common continuation labels. It also references 64-bit-mode warning strings and many descriptor table labels defined earlier in the chunk. This function continues past the chunk boundary.

## State

The only global mutable state visible here is `cpu_enabled`. Its value directly affects instruction availability in `x86_new_jmp` and `yasm_x86__parse_insn`, while `yasm_x86__parse_cpu` is the mutator.

The generated parser functions use stack-local bytecode descriptor buffers rather than named structs. Important state is held at negative `ebp` offsets: selected table pointer, encoded immediates, opcode bytes, REX/prefix bytes, operand counters, operand mismatch flags, and temporary expression/EA pointers. Because the source is generated assembly, these fields are implicit and should be treated as ABI-sensitive generated layout, not as hand-maintained local variables.

The current x86 mode is read from external byte `yasm_x86_LTX_mode_bits`; mode checks reject 64-bit-only or not-64-bit descriptors and adjust REX prefix handling.

## Risks

- This is generated assembly; manual edits risk desynchronizing it from the real generator/source (`x86id.c`/`x86id.re`) and from exact object-format test expectations.
- Control flow relies on many computed jump tables. A missing, moved, or misaligned table entry would silently redirect parsing to the wrong label.
- Descriptor records are fixed-width and accessed by numeric offsets. Any change to descriptor layout must update every generated access pattern.
- `cpu_enabled` is global process state. CPU parsing has side effects that influence later instruction parsing, so tests can be order-sensitive if state is not reset.
- The chunk ends mid-function. Any isolated analysis of `yasm_x86__parse_check_id` from this chunk is incomplete; its final return paths, common success/failure labels, and some warning/error behavior are outside the requested range.
- Diagnostics include literal strings containing `` `s' `` rather than a visible `%s`; this may be intentional generated test data or a conversion artifact and should be verified against the generator before changing.

## Unresolved Cross-Chunk References

- `yasm_x86__parse_check_id` continues after line 22727. Labels already referenced in this chunk but requiring later-line resolution include `.L7141`, later `.L9136` continuations, final `.L999` failure handling, epilogue labels, and additional identifier branches.
- Several descriptor tables defined before line 6275 are used extensively by `yasm_x86__parse_check_id`; later chunks likely finish the mapping from textual mnemonics/registers/prefixes to these table labels.
- The semantic definitions for descriptor bitfields and operand type/action constants are not present in this generated assembly. They must be reconciled with the source generator or related x86 parser headers when producing a per-file merged report.


### chunk_67ae1f3e485e_0002 lines 22728-26132

# Chunk Research: chunk_67ae1f3e485e_0002

Source path: `sources/yasm/modules/objfmts/coff/tests/x86id.asm`
Line range: 22728-26132

## Scope And Role

This chunk is the final line range of the generated assembly implementation of `yasm_x86__parse_check_id`. The function entry is outside this chunk at `yasm_x86__parse_check_id`, but this range contains a large suffix of its case-dispatch automaton and the shared success epilogues at lines 26111-26129.

The parser walks a candidate x86 identifier byte-by-byte through `ecx`, compares each byte in a case-insensitive way by explicit uppercase/lowercase ASCII tests, and writes a recognized instruction/register/prefix descriptor into the caller-provided output buffer at `edi`. In this chunk, the recognized families include many x87/FPU mnemonics, Cyrix SMM forms, SSE/SSE2-ish packed/scalar forms, `setcc` aliases, shifts, string operations, segment/prefix/register-like identifiers, and several mode-sensitive 64-bit cases.

## APIs And Outputs

- Exported function in scope by continuation: `yasm_x86__parse_check_id`, declared globally before this chunk and closed by the `.Lfe4` size marker at lines 26130-26131.
- Input/output convention visible in this chunk:
  - `ecx` is the current scan pointer into the identifier.
  - `edi` points to an output record; recognized instructions write at least `[edi]`, usually `[edi+4]`, and often `[edi+8]`.
  - `ebx` holds the original identifier pointer and is used for diagnostics and digit-derived opcodes.
  - `esi` is passed into `yasm__warning`/`yasm__error` as diagnostic context.
  - `eax` is the return code at `.L926`.
- Return codes visible in this chunk:
  - `eax = 0` for unrecognized/invalid or warning-only rejected 64-bit cases via `.L8702` and the earlier `.L1005` fallback.
  - `eax = 1` for recognized instruction descriptors via `.L8696`.
  - `eax = 3` for direct register/class ids via `.L8699`.
  - `eax = 4` for one 64-bit-warning segment-related direct id path via `.L8700`.
  - `eax = 5` for special compact ids via `.L8697`.
- Descriptor families written to `[edi]` include `farith_insn`, `farithp_insn`, `fldstp_insn`, `fstsw_insn`, `fstcw_insn`, `twobytemem_insn`, `onebytemem_insn`, `twobyte_insn`, `threebyte_insn`, `fnstsw_insn`, `fldnstcw_insn`, `fiarith_insn`, `fildstp_insn`, `ffree_insn`, `fcmovcc_insn`, `fcom_insn`, `fcom2_insn`, `fbldstp_insn`, `cyrixsmm_insn`, `svdc_insn`, `arith_insn`, `ssess_insn`, `sseps_insn`, `str_insn`, `ldstmxcsr_insn`, `onebyte_insn`, `sldtmsw_insn`, `shift_insn`, `ssessimm_insn`, `ssepsimm_insn`, `shlrd_insn`, `setcc_insn`, `f6_insn`, and `not64_insn`.
- Numeric constants in `[edi+4]` and `[edi+8]` encode opcode/template/feature/operand metadata. The assembly chunk does not define their bit layout; it only emits generated constants.

## Control Flow

Most labels in this chunk are continuations from the large top-level dispatch table in earlier chunks. Each local subtree consumes one or more characters with `inc ecx`, compares `BYTE [ecx]` against expected uppercase/lowercase ASCII bytes, and either continues to a deeper label, rejects through `.L1005`, or accepts after verifying the following byte is the NUL terminator.

The range opens in the middle of an x87 arithmetic path that accepts an optional `p`/`P` suffix: the no-suffix path writes `farith_insn` and the suffix path writes `farithp_insn`. The next blocks recognize FPU control/status and load/store forms such as `fstcw`, `fnstcw`, `fstsw`/`fnstsw`, `fldenv`/`fstenv`, `fldcw`, `fld...`, `fist...`, `fild`, `fbld`/`fbstp`, `ffree`/`ffreep`, `fcom`/`fcomp`, and `fcmovcc` variants. These paths converge on shared metadata finalizers such as `.L9136` (`[edi+8] = 4096`), `.L9130` (`[edi+8] = 4128`), `.L9078` (`[edi+8] = 4098`), and `.L8696` (`eax = 1`).

Several dispatch-table subtrees are embedded in this chunk:

- `.L7863` maps a letter range to shift/rotate-related continuations.
- `.L7931` maps characters after an earlier prefix to digit and instruction continuations.
- `.L8375` and `.L8450` map condition-code letters for `setcc`-style forms, duplicating uppercase and lowercase ranges.

The middle of the chunk handles non-FPU instruction groups. Examples include Cyrix SMM descriptors (`cyrixsmm_insn`, `svdc_insn`), SSE scalar/packed descriptors (`ssess_insn`, `sseps_insn`, `ssessimm_insn`, `ssepsimm_insn`), `ldstmxcsr_insn`, `sldtmsw_insn`, direct one-byte instructions, string operations, and direct register/class codes. The setcc block from lines 25473-25884 is especially table-driven: it accepts condition aliases with optional trailing `e` and emits different `[edi+4]` condition selector constants before sharing `.L9186` to set `[edi+8] = 4`.

The tail at lines 25980-26120 handles shift-like and F6-group forms. It recognizes variants that emit `shift_insn`, `onebyte_insn`, `f6_insn`, and a special direct id. It also includes a 64-bit invalid-instruction diagnostic path that emits `not64_insn` after calling `yasm__error`.

The function epilogue at `.L926` restores `esp` from the frame, pops `ebx`, `esi`, and `edi`, executes `leave`, and returns. This common epilogue is used by all return paths in and before this chunk.

## State And Data Dependencies

- The parser state is the current `ecx` scan position. Success paths require the identifier to end exactly where expected; almost every accept path checks `cmp BYTE [ecx], 0` after the final `inc ecx`.
- The output record at `edi` is mutated in place. Accepted instruction paths generally write:
  - `[edi]`: descriptor pointer or small direct id.
  - `[edi+4]`: generated opcode/template constant.
  - `[edi+8]`: generated flags/feature/operand mask, often through shared labels.
- Global state dependency: `yasm_x86_LTX_mode_bits` is read to branch on 64-bit mode. Some identifiers are only valid in 64-bit mode, some are rejected in 64-bit mode, and some produce a warning in 64-bit mode before returning a non-instruction result.
- External diagnostics:
  - `yasm__warning` is called for 64-bit mode cases using strings `LC13`, `LC15`, and `LC16`.
  - `yasm__error` is called with `LC14` for invalid-in-64-bit cases before emitting `not64_insn`.
- Read-only jump tables are interleaved with code via `section .rodata` and `section .text`. Control depends on correct relocation of `.L7863`, `.L7931`, `.L8375`, and `.L8450`.
- Shared labels from earlier in the function remain active: `.L999` consumes the rest of an invalid token and `.L1005` returns `eax = 0`; both are defined before this chunk but heavily targeted from this range.

## Dependencies

- Depends on the generated instruction descriptor symbols defined elsewhere in `x86id.asm` or linked test objects, including all `*_insn` symbols written to `[edi]`.
- Depends on diagnostic strings `LC13`, `LC14`, `LC15`, and `LC16`, which are defined before the function body.
- Depends on external functions `yasm__warning` and `yasm__error`.
- Depends on global mode variable `yasm_x86_LTX_mode_bits`.
- Depends on the function prologue outside this range for setting `edi`, `ecx`, `esi`, and `ebx`.
- Depends on earlier top-level and intermediate dispatch labels to reach the labels that begin this chunk.

## Risks And Edge Cases

- This is generated parser assembly with dense numeric constants. A single wrong constant or shared-finalizer jump changes the instruction template or required CPU/operand metadata without any local semantic names to catch the error.
- The code treats any positive byte after an expected terminal point as extra identifier text and rejects through `.L999`; non-positive bytes are treated as terminators by `jle` checks. That signed-byte behavior is inherited from the generated parser and may be surprising for non-ASCII input.
- The many uppercase/lowercase duplicate branches are easy to desynchronize if manually patched.
- 64-bit mode paths mix three behaviors: warn and return 0, error and still emit `not64_insn`, or accept only in 64-bit mode. These paths depend on shared labels `.L9214`, `.L9215`, and `.L9187`; misrouting can change diagnostics and return classification.
- Interleaved `.rodata` jump tables inside the function make line-oriented chunking fragile. A merged analysis must preserve that these data blocks are local dispatch tables, not standalone exports.
- The reportable instruction names are inferred from descriptor symbols and character tests; this chunk does not contain source-level mnemonic comments.

## Unresolved Cross-Chunk References

- The entry point, initial dispatch table `.L1000`, prologue setup, and many incoming edges are in earlier lines. This chunk cannot by itself map every starting mnemonic prefix to the labels shown here.
- `.L999` and `.L1005` are defined before this chunk; this range only uses them. Their behavior was checked outside the requested range to interpret invalid-path control flow.
- Descriptor symbol definitions such as `farith_insn`, `twobyte_insn`, `setcc_insn`, and `not64_insn` are outside this line range.
- The numeric encoding scheme for `[edi+4]` and `[edi+8]` is outside this chunk and likely belongs to generated x86 instruction template tables.
- Strings `LC13`-`LC16` and the external diagnostic function declarations are outside the chunk, although their use is visible here.

