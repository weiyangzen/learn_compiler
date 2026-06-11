# Research: sources/mold/src/icf.cc

Source group: `group-007379-729c9fa6e128`
Grouped report: `Docs/researches/groups/group-007379-729c9fa6e128_research.md`

## `sources/mold/src/icf.cc`

- Purpose: implements Identical Code Folding by hashing section contents plus progressively deeper relocation neighborhoods until equivalence classes stabilize.
- Important symbols/configuration:
  - `is_eligible()` gates foldable sections: alloc, non-empty, non-`SHT_NOBITS`, not synthesized `__start_/__stop_` names, plus target- and option-specific rules for executable/data sections.
  - `merge_leaf_nodes()` does early exact merging for sections with no outgoing edges.
  - `compute_digest()` hashes contents, flags, FDE/CIE metadata, relocations, and symbol identity/leader state using `SipHash13_128`.
  - `gather_edges()` builds the section graph; `propagate()` iteratively rehashes from downstream digests; `count_num_classes()` checks convergence.
  - final grouping assigns `leader` sections and sweep kills duplicates.
- Dependencies: `mold.h`, `../lib/siphash.h`, TBB, random-byte source, EH-frame metadata.
- Integration role: size optimization pass after section/relocation normalization and before final emission.
- Risks:
  - equivalence is hash-based; cryptographic hashing makes collisions unlikely but not impossible;
  - behavior depends on careful handling of address-taken sections and option flags like `icf_all` / `ignore_data_address_equality`;
  - convergence logic is heuristic-backed in comments rather than locally proven.
- Study notes: mold keeps a separate base digest (`digests[2]`) and alternates between two working buffers for propagation rounds.
