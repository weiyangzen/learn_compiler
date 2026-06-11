# Research: sources/llvm-project/llvm/lib/Transforms/Utils/IRNormalizer.cpp

Source group: `group-006689-a5f6712949f7`
Grouped report: `Docs/researches/groups/group-006689-a5f6712949f7_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/IRNormalizer.cpp`
- Purpose: normalizes IR for easier semantic diffing by renaming/reordering instructions and basic blocks without intended semantic change.
- Important symbols/configuration: `IRNormalizer` with `IRNormalizerOptions`; naming pipeline (`nameFunctionArguments`, `nameBasicBlocks`, `nameInstruction`, `foldInstructionName`); reordering pipeline (`reorderInstructions`, `reorderDefinition`, operand/PHI reordering); deterministic `hash_16_bytes`.
- Dependencies: `SetVector`, `SmallPtrSet`, `IRBuilder`, `InstIterator`, pass infrastructure, and instruction/classification APIs like `mayHaveSideEffects`, `isCommutative`, intrinsic IDs.
- Integration role: post-processes functions into a stable textual form so output from different pass pipelines can be compared more meaningfully.
- Risks/limits: only reorders within a basic block; skips sensitive constructs like musttail calls and certain convergence/deopt intrinsics; naming hashes are truncated substrings, so collisions are possible in principle though not handled here.
- Study notes: outputs are side-effecting or `ret` instructions; “initial” instructions are user-visible values with only immediate operands; output footprint hashing ties names to downstream effect sites; PHI incoming pairs are sorted by predecessor block name.
