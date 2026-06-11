# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vbuffer_mubuf.s

Source group: `group-006805-9173f17c7a51`
Grouped report: `Docs/researches/groups/group-006805-9173f17c7a51_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vbuffer_mubuf.s`

Purpose: MC assembler regression test for GFX1250 `vbuffer/mubuf` instruction parsing and byte encoding. It exercises a very wide slice of the opcode table: loads, stores, typed `d16` variants, many atomics, cache/thread/scope modifiers, and a few GFX1250-only forms.

Important symbols/configuration: the `RUN:` lines drive `llvm-mc` with `-triple=amdgcn -mcpu=gfx1250 -show-encoding` and a negative compatibility pass with `-mcpu=gfx1200`. `GFX1250` checks assert exact assembled text plus 12-byte encodings. `GFX12-ERR` checks assert older GPUs reject newer syntax/features. Repeated operand coverage targets destination register extremes (`v5`, `v255`, register tuples near the upper limit), resource descriptors (`s[8:11]`, `s[12:15]`, `s[96:99]`), scalar offset sources (`s3`, `s101`, `m0`), addressing flags (`idxen`, `offen`), offset values (`0`, `7`, `8388607`), and memory semantics (`th:*`, `scope:*`).

Dependencies/integration role: depends on `llvm-mc`’s AMDGPU parser, operand validation, mnemonic canonicalization, and encoder tables, plus `FileCheck` for stable text matching. In the LLVM test suite this is a golden conformance file for newly added GFX1250 MUBUF/VBUFFER ISA support and cross-generation gating.

Risks: the file is intentionally exhaustive and therefore brittle. Any encoding-field reshuffle, mnemonic renaming, or diagnostic wording change will require mass test edits. Some lines verify canonical pretty-printing rather than source preservation, e.g. source aliases like `TH_ATOMIC_RT_RETURN` checking back as `TH_ATOMIC_RETURN scope:SCOPE_SE`, and legacy spellings like `buffer_atomic_min_f64` / `max_f64` canonicalizing to `_min_num_` / `_max_num_`. Duplicate-looking cases are meaningful because they lock down normalization rules. The older-GPU negative checks also depend on exact error text such as `nv is not supported on this GPU` and `instruction not supported on this GPU`.

Study notes: the most interesting deltas are GFX1250-only features. `nv` is accepted on GFX1250 for selected vbuffer/mubuf forms but explicitly rejected on `gfx1200`. Several `f64` atomics are likewise accepted on GFX1250 and rejected on older hardware. For reading the encodings, this file is useful as a map from textual modifiers to bit changes: `idxen`/`offen` flip bits in the addressing byte, `th`/`scope` alter the semantic-control byte, and large immediate offsets occupy the trailing bytes.
