# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/ppc64/ppc64-relocs.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/ppc64/ppc64-relocs.s`
Purpose: broad PPC64 ELF/JITLink smoke test covering TOC-based data access, local/external calls, `@notoc`, PC-relative string materialization, branch-rel14, and many halfword relocation kinds. Key symbols are `id`, `id1`, `test_reference_*`, `test_*_call`, `bar`, `foobar`, `reloc_addr14`, `reloc_half16`, plus TOC entries `.LC0/.LC1` and local/global data `.L.str` / `local_var`; `LE` switches endianness-sensitive `.reloc` offsets. Dependencies are absolute externals supplied on the command line (`external_var`, `puts`, `foo`, `low_addr`). Integration role: regression coverage for PPC64 JITLink fixup decoding across ABIv2 TOC setup, PLT stub generation, and endian-sensitive fixup placement; risk is that it is mostly a load/no-crash smoke test, so many relocation families are not value-checked with `-check`.
