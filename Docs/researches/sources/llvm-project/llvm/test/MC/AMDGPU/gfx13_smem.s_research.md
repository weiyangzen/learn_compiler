# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_smem.s

Source group: `group-006873-ee3a0cb0570d`
Grouped report: `Docs/researches/groups/group-006873-ee3a0cb0570d_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_smem.s`
- Purpose: positive assembly and disassembly test for GFX13 scalar memory and prefetch instructions, including new narrow loads, large-width loads, cache-control modifiers, and probe/prefetch forms.
- Configuration: first `RUN` checks assembly text plus encoding, second `RUN` extracts encodings and re-disassembles them, validating both assembler and disassembler with `GFX13`, `GFX13-ASM`, and `GFX13-DIS` prefixes.
- Important symbols and coverage: prefetch/probe ops (`s_prefetch_inst`, `s_prefetch_data`, `s_atc_probe*`, `s_dcache_inv`), scalar loads (`s_load_i8/u8/i16/u16/b32/b64/b96/b128/b256/b512`), and buffer variants (`s_buffer_load_*`). Operand coverage includes SGPR tuples, `vcc`, `vcc_lo`, `vcc_hi`, `m0`, literal offsets, `th:TH_LOAD_*`, `scope:SCOPE_*`, `nv`, and `scale_offset`.
- Integration role: this file is the ABI/binary-tooling guardrail for SMEM encoding layout on GFX13. It checks register encoding aliases, immediate-vs-register address forms, large destination tuple encoding, modifier bit placement, and disassembly normalization.
- Dependencies visible here: `llvm-mc`, `%extract-encodings`, and `FileCheck`. Unlike the image test, this one explicitly validates round-trip stability between assembler and disassembler.
- Risks: the test is extremely encoding-specific, so backend bitfield reshuffles will cause large but low-level diffs. It also encodes many boundary-like register cases (`s[96:99]`, `s[100:101]`, `vcc`, `m0`), making it sensitive to register-class or alias changes.
- Study notes: the file is easiest to understand by lanes of variation: opcode width/signing, source resource kind (`s[...]` vs buffer `s[...:...]`), address source kind (SGPR, special SGPR, literal), then cache semantics (`th`, `scope`, `nv`, `scale_offset`). The round-trip `GFX13-DIS` path makes it especially useful for spotting canonical disassembly spellings versus accepted assembly aliases.
