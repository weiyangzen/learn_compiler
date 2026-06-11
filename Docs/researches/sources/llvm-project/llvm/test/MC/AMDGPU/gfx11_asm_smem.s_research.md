# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_smem.s

Source group: `group-006768-65ed762be8ae`
Grouped report: `Docs/researches/groups/group-006768-65ed762be8ae_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_smem.s`
- Purpose: main GFX11 SMEM assembler coverage file, combining positive encoding checks for supported instructions with negative checks for removed/unsupported ones.
- Important symbols/configuration: `llvm-mc -show-encoding` verifies exact encodings; a second `not llvm-mc` pass checks unsupported instructions emit errors. Operands vary across scalar destinations/sources (`s5`, `s101`, `vcc_lo`, `vcc_hi`, `m0`, `null`), register tuples, immediates, `offset:...`, and cache flags `glc`/`dlc`.
- Coverage: supported forms include `s_load_b32/b64/b128/b256/b512`, `s_buffer_load_*`, cache invalidate ops (`s_dcache_inv`, `s_gl1_inv`), and ATC probe instructions. Unsupported coverage is extensive: scalar stores, scratch SMEM ops, SMEM atomics, memory-time ops, discard ops, and their `glc`/`dlc` variants.
- Dependencies/integration role: this is a high-value ABI/tooling test because it locks down operand encodings, register-number packing, aliasable destinations like `vcc`/`null`, and the GFX11 supported-instruction surface.
- Risks: very broad and therefore brittle to encoding-table churn; because unsupported forms are enumerated exhaustively, feature enablement on GFX11 would require large coordinated updates.
- Study notes: useful patterns are destination/register-class encoding boundaries (`s101`, `vcc`, `null`), how immediate offsets are materialized in trailing bytes, and which pre-GFX11 SMEM families were intentionally removed.
