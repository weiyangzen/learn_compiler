# Research: sources/llvm-project/llvm/test/MC/AArch64/build-attributes-asm-aeabi-err-headers.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/build-attributes-asm-aeabi-err-headers.s`
Purpose: negative coverage for `.aeabi_subsection` header parsing and public-subsection invariants. Key configuration checks name presence, `required|optional`, `uleb128|ntbs`, plus hard rules like `aeabi_pauthabi` must be required/ULEB128 and `aeabi_feature_and_bits` optional/ULEB128; risk is parser permissiveness or broken invariant enforcement.
