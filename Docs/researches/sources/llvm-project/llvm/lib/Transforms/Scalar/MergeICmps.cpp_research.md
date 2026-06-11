# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/MergeICmps.cpp

Source group: `group-006680-9345ccef5fb4`
Grouped report: `Docs/researches/groups/group-006680-9345ccef5fb4_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/MergeICmps.cpp`
- Purpose: merges chains of integer equality/inequality comparisons over contiguous memory into larger compares, typically via `memcmp`, to reduce branches and code size.
- Important symbols/configuration:
  - `BCEAtom` represents a load from a constant offset relative to a base.
  - `BaseIdentifier` gives deterministic base ordering so sorts are stable across runs.
  - `BCECmp`, `BCECmpBlock`, and `BCECmpChain` model a phi-fed comparison chain and its mergeable groups.
  - Uses profile-weight repair unless `ProfcheckDisableMetadataFixes` is set externally.
- Dependencies/integration:
  - Depends on AA, TLI, TTI, dominator updates, load analysis, libcall builders, and block utilities.
  - Runs only if `TTI.enableMemCmpExpansion(...)` is true and `memcmp` is emittable for the target/module.
  - Uses `DomTreeUpdater` to build replacement blocks and delete old chain blocks.
- Core behavior:
  - Recognizes a specific CFG shape: a PHI block fed by a chain of compare blocks where each block exits to the PHI on failure.
  - Extracts load+GEP operands, requires simple loads in address space 0, unconditional dereferenceability, and limited uses.
  - Sorts comparisons by base/offset, groups contiguous ranges, and replaces each group with either one cloned `icmp` or a `memcmp(...) == 0`.
  - Rewires predecessors to the new chain and deletes the old blocks.
- Risks:
  - Pattern matcher is intentionally conservative; extra side work in compare blocks usually aborts the whole chain unless the initial block can be split safely.
  - Requires exact CFG/PHI structure and non-address-taken blocks.
  - Reordering unmerged comparisons is avoided to prevent poison/semantic issues.
- Study notes:
  - Focus on `processPhi`, `visitCmpBlock`, `mergeBlocks`, and `mergeComparisons`.
  - The pass is more about CFG recognition and safe block reconstruction than about raw compare folding.
