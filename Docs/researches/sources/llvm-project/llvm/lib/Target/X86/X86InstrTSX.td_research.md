# Research: sources/llvm-project/llvm/lib/Target/X86/X86InstrTSX.td

Source group: `group-006625-4f40bb393092`
Grouped report: `Docs/researches/groups/group-006625-4f40bb393092_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrTSX.td`
- Purpose: models Intel TSX/RTM instructions and HLE prefixes.
- Important symbols/config: custom DAG node `X86xtest`; pseudo `XBEGIN` with `usesCustomInserter = 1`; real branch encodings `XBEGIN_2` and `XBEGIN_4`; pseudo `XABORT_DEF`; real instructions `XEND`, `XTEST`, `XABORT`; asm-parser-only prefixes `XACQUIRE_PREFIX`, `XRELEASE_PREFIX`.
- Dependencies: uses `Pseudo`, `Ii16PCRel`, `Ii32PCRel`, `Ii8`, `TB`, predicates like `HasRTM`, and intrinsics `int_x86_xbegin/xend/xabort`.
- Integration role: splits TSX support between IR-facing pseudos (`XBEGIN`) and real encodings emitted later, likely by custom inserter/lowering logic. `XABORT_DEF` exists purely to model `EAX` on the abort path.
- Risks: this file depends on external custom inserter behavior not shown here; the pseudo/real split is easy to misunderstand when debugging MIR or MC output. HLE prefixes are parser-only and intentionally not preferred in codegen.
- Study notes: follow `XBEGIN` carefully. It is the key example in this subset of a pseudo instruction used to represent structured control flow before final branch encoding selection.
