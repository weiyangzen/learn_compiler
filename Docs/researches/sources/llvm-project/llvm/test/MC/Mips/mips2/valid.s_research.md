# Research: sources/llvm-project/llvm/test/MC/Mips/mips2/valid.s

Source group: `group-006925-69a2c75b1adf`
Grouped report: `Docs/researches/groups/group-006925-69a2c75b1adf_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips2/valid.s`
Positive assembler/printer test for MIPS2 using `-show-encoding -show-inst`; it mixes direct encodings, alias lowering (`add`/`sub`/`move`/`not`/`sgt`), fixups (`j 1f`, `j a`), and `%hi/%lo(g_8)` relocation operands on loads/stores. Key symbols are label `a:`, local label `1:`, object symbol `g_8`, and many `CHECK`ed `MCInst` names; study it as the baseline “what MIPS2 accepts and canonicalizes,” noting that printer normalization means checked text is often not identical to the source spelling.
