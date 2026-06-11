# Research: sources/llvm-project/llvm/lib/Transforms/Utils/AddDiscriminators.cpp

Source group: `group-006686-c9264218e702`
Grouped report: `Docs/researches/groups/group-006686-c9264218e702_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/AddDiscriminators.cpp`
- Purpose: assigns DWARF base discriminators to IR instructions so identical source line/file locations in different CFG contexts remain distinguishable to sample-profile consumers.
- Important symbols: `addDiscriminators(Function&)` is the full algorithm; `shouldHaveDiscriminator()` excludes most intrinsics except memory intrinsics; the first pass assigns discriminators when the same `(filename,line)` appears in multiple basic blocks, and the second pass distinguishes multiple calls/invokes on the same source line inside one block.
- Configuration: hidden `no-discriminators` disables the pass; when `EnableFSDiscriminator` is set, it creates a flow-sensitive discriminator variable in the module.
- Dependencies: uses debug metadata (`DILocation`), `sampleprofutil` helpers, dense maps/sets keyed by `(filename,line)`, and `cloneWithBaseDiscriminator`.
- Integration role: new PM function pass returning `none()` on change because debug metadata is mutated.
- Risks: discriminator encoding can fail (`cloneWithBaseDiscriminator` returning null), in which case the pass logs only under `LLVM_DEBUG`; deterministic behavior depends on intentionally skipping most intrinsics to avoid debug-level-dependent discriminator assignment.
- Study notes: the implementation here is broader than the boundary-focused description in the file header: it scans all instructions and tracks repeated source locations by block, then separately handles repeated calls on the same line.
