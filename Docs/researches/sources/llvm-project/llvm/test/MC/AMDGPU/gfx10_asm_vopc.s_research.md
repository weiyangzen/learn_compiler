# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_asm_vopc.s

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_asm_vopc.s`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_asm_vopc.s/chunk-c3b40e3f4586-00001-of-00002_research.md` |
| 2 | 262144-470418 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_asm_vopc.s/chunk-c3b40e3f4586-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-c3b40e3f4586-00001-of-00002`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_asm_vopc.s`

Partial LLVM MC regression test for AMDGPU GFX10 VOPC compare instruction assembly. The visible chunk exercises `v_cmp_*` opcodes for `gfx1010` under both `+wavefrontsize32` and `+wavefrontsize64`, validating encodings and rejecting mode-invalid result operands.

Important configuration is in the `RUN:` lines. The test invokes `llvm-mc -triple=amdgcn -mcpu=gfx1010` with `-show-encoding`, then checks output through `FileCheck` prefixes `W32` and `W64`. Separate negative runs redirect diagnostics and use `W32-ERR`/`W64-ERR` with `--implicit-check-not=error:` to ensure only expected operand-mode errors occur. `not llvm-mc` is used because the full file intentionally includes invalid cases for each mode.

The main symbols are AMDGPU assembly mnemonics rather than program symbols. Covered instruction families include visible `v_cmp_*_f32`, `v_cmp_*_f64`, `v_cmp_*_i32`, `v_cmp_*_i16`, `v_cmp_*_i64`, `v_cmp_*_u64`, and `v_cmp_class_*`. The test systematically varies destination mask registers: `vcc` is valid in wave64 and rejected in wave32, while `vcc_lo` is valid in wave32 and rejected in wave64. Source operand coverage includes VGPRs (`v1`, `v255`, register pairs like `v[1:2]`, `v[254:255]`), SGPRs (`s1`, `s101`, `s[2:3]`, `s[100:101]`), special registers (`vcc_lo`, `vcc_hi`, `vcc`, `exec_lo`, `exec_hi`, `exec`, `m0`), inline literals (`0`, `-1`, `0.5`, `-4.0`), and literal constants requiring trailing dword encoding (`0xaf123456`, `0x3f717273`, `0xfe0b`, `0x3456`).

Dependencies are LLVM’s AMDGPU assembler/disassembler encoding tables, `llvm-mc`, and `FileCheck`. The file integrates into LLVM’s MC test suite as an ABI/binary-tooling guard: it pins exact machine-code byte sequences for GFX10 VOPC encodings and verifies operand legality changes with wavefront size.

Risks are mainly maintenance and coverage drift. The test is large and generated-looking, so updates to register numbering, operand constraints, literal encoding, or wavefront-specific VCC handling can cause broad failures. Because the chunk is partial, later sections may add more opcodes or invalid forms not visible here.

Study notes: VOPC encodings here show opcode progression in the high bytes, while source operand encodings expose AMDGPU’s register and inline-constant numbering. Pay attention to the destination convention: `vcc` vs `vcc_lo` is the central wave64/wave32 distinction being tested. Literal operands append a 32-bit little-endian immediate after the base 4-byte instruction.

### Chunk 2: `chunk-c3b40e3f4586-00002-of-00002`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_asm_vopc.s`

This chunk is a large AMDGPU MC assembly regression test for GFX10 VOPC compare instructions. It verifies exact machine-code encodings and mode-specific operand legality for wave64 versus wave32 predicate destinations.

Important visible symbols and conventions:
- `W64` / `W32` check prefixes validate successful encodings.
- `W32-ERR` / `W64-ERR` validate rejected operand forms with `:[[@LINE-2]]` line-relative diagnostics.
- Predicate destinations are mode-sensitive:
  - `vcc` is accepted in `W64` paths and rejected in `W32` paths.
  - `vcc_lo` is accepted in `W32` paths and rejected in `W64` paths.
- Operand coverage includes VGPRs (`v1`, `v[1:2]`, `v255`, `v[254:255]`), SGPRs (`s1`, `s[2:3]`, `s101`, `s[100:101]`), special registers (`vcc`, `vcc_lo`, `vcc_hi`, `exec`, `exec_lo`, `exec_hi`, `m0`), inline constants (`0`, `-1`, `0.5`, `-4.0`), and literal immediates (`0xaf123456`, `0x3f717273`, `0xfe0b`, `0x3456`).
- Literal immediates are checked as `0xff` source selectors followed by little-endian 32-bit literal bytes.

Instruction families covered in this visible chunk include:
- 64-bit signed/unsigned compares: `v_cmp_{f,lt,eq,le,gt,ne,ge,t}_{i64,u64}`.
- `v_cmp_class_f64`.
- 16-bit unsigned compares: `v_cmp_{lt,eq,le,gt,ne,ge}_u16`.
- 32-bit unsigned compares: `v_cmp_{f,lt,eq,le,gt,ne,ge,t}_u32`.
- 16-bit floating compares including ordered/unordered and negated predicates: `v_cmp_{f,lt,eq,le,gt,lg,ge,o,u,nge,nlg,ngt,nle,neq,nlt,tru}_f16`.

Dependencies are LLVM’s MC test infrastructure: the assembly is intended for `llvm-mc`-style AMDGPU parsing/encoding and `FileCheck`-style validation, though the actual `RUN:` lines are not visible in this chunk.

Integration role: this file guards AMDGPU assembler behavior for GFX10 VOPC encoding tables, operand classes, literal handling, and wave32/wave64 predicate-register legality. It is especially useful when changing AMDGPU TableGen instruction definitions, operand matchers, or MC validation rules.

Risks and study notes:
- The file is highly repetitive and likely generated; manual edits risk inconsistent coverage or stale byte encodings.
- `[@LINE-2]` diagnostics are fragile: inserting lines between an instruction and its expected error can silently break intent.
- Exact byte checks are ABI/tooling-relevant because they lock assembler output, not just parser acceptance.
- Do not treat the `W32-ERR`/`W64-ERR` lines as redundant; they assert that the opposite wave mode rejects otherwise encodable instructions.
