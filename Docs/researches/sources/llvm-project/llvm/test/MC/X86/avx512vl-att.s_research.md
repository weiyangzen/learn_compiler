# Research: sources/llvm-project/llvm/test/MC/X86/avx512vl-att.s

Source group: `group-006981-6e3ca01d22b0`
Grouped report: `Docs/researches/groups/group-006981-6e3ca01d22b0_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512vl-att.s`
- **Purpose:** Large AVX-512 VL encoding regression suite in AT&T syntax, covering many instruction families beyond a single extension point.
- **Important symbols/configuration:** Uses `llvm-mc --show-encoding` and FileCheck. Visible instruction groups include `vblendmpd/ps`, `vpblendmd/mq`, `vptestm*` and `vptestnm*`, `vpmovd2m/q2m` and `vpmovm2d/q`, `vcompress*`, `vexpand*`, `vpabsd/q`, and extensive `vgather*`/`vscatter*` and `vpgather*`/`vpscatter*` forms.
- **Coverage shape:** The file stresses `xmm` and `ymm` VL variants, high-numbered vector registers, many mask registers, merge and zero masking, broadcast decorators (`{1to2}`, `{1to4}`, `{1to8}`), compressed-displacement boundaries, and indexed gather/scatter addressing with `xmm31`/`ymm31`.
- **Dependencies:** Depends on the X86 MC assembler’s EVEX encoding tables, tuple-type displacement compression rules, gather/scatter address-form validation, and FileCheck output stability.
- **Integration role:** This is a broad regression anchor for the AVX-512VL assembler surface. It protects many unrelated EVEX features at once: mask destinations, broadcast semantics, memory tuple scaling, mask/vector move instructions, and indexed memory encodings for gather/scatter.
- **Risks:** The file is huge and dense, so local failures can be hard to diagnose. Duplicate-looking cases are common, which is good for locking edge encodings but makes review difficult. It is still assembler-only: no semantic validation, no decoder coverage in this file, and no explicit invalid-form checks.
- **Study notes:** The displacement choices are not arbitrary: pairs like `2032/2048`, `508/512`, `1016/1024`, and `4064/4096` are tuple-boundary probes for compressed displacement rules. The gather/scatter block is especially useful for studying how element size, index vector width, and destination width affect opcode selection and EVEX length bits.
