# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AMDGPU/gfx942-mfma.s

Source group: `group-007059-27c0757fc52c`
Grouped report: `Docs/researches/groups/group-007059-27c0757fc52c_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AMDGPU/gfx942-mfma.s`
Purpose: a broad opcode-surface test for `gfx942` matrix instructions, covering many `v_mfma_*` and `v_smfmac_*` variants across F32/F64/F16/BF16/I8/BF8/FP8 forms.

Important symbols/configuration: the `RUN` line selects `-mcpu=gfx942` with timeline output. The body exercises both AGPR and VGPR destinations, packed/low-bit formats (`4b`, `2b`, `16b`), control modifiers like `blgp:7`, and `v_smfmac_*` options such as `cbsz:3 abid:1`. Checks assert 78 instructions, 701 cycles, and detailed resource mapping.

Dependencies: depends on `llvm-mca`, the gfx942 AMDGPU scheduling model, assembler support for newer MFMA/SMFMAC spellings, and `FileCheck`.

Integration role: this file acts as a feature matrix for gfx942 instruction modeling, verifying which operations consume `HWXDL` versus `HWVALU` and checking specific latency/throughput values for selected F64 forms.

Risks: because it mixes many instruction families in one file, backend changes can cause large diffs. The test is also asymmetrical: only some instructions have explicit latency assertions, while the long resource table is the primary coverage for the rest.

Study notes: the resource split is the main lesson. Most packed MFMA/SMFMAC forms are expected on `HWXDL`, while the checked F64 MFMA forms remain on `HWVALU`, making this file useful for understanding how `llvm-mca` classifies AMD matrix hardware.
