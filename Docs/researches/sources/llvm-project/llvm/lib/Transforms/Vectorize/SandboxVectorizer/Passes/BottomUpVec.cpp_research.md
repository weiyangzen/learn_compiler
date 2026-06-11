# Research: sources/llvm-project/llvm/lib/Transforms/Vectorize/SandboxVectorizer/Passes/BottomUpVec.cpp

Source group: `group-006699-2d1d9ebd02ee`
Grouped report: `Docs/researches/groups/group-006699-2d1d9ebd02ee_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/SandboxVectorizer/Passes/BottomUpVec.cpp`
- Purpose: implements the main recursive bottom-up vectorization region pass.
- Important symbols: debug knobs `sbvec-always-verify`, `sbvec-stop-at`, `sbvec-stop-bndl`; `createVectorInstr` builds widened IR for supported opcodes; `vectorizeRec` builds a post-order `Action` tree from legality results; `emitVectors` materializes vectors/packs/shuffles/unpacks; `tryEraseDeadInstrs` removes dead scalar remnants.
- Dependencies/configuration: depends on `LegalityAnalysis`, `InstrMaps`, `VecUtils`, SandboxIR instruction builders, and LLVM verification in debug mode; insertion points are computed from lowest instructions/PHIs in a BB.
- Integration role: consumes a seed slice (`Region::getAux()`), recursively widens producer bundles where legal, and preserves external scalar uses by emitting unpack/extract sequences.
- Risks/study notes: supported opcode set is selective; vector load/store alignment is copied or left minimal elsewhere; many TODOs note missing debug-info propagation, better placement, and broader opcode support; dead-instruction cleanup only removes candidates with zero uses after vector emission.
