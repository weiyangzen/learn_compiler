# Research: sources/perfetto/src/base/intrusive_tree.cc

Source group: `group-007484-1a5c652074d4`
Grouped report: `Docs/researches/groups/group-007484-1a5c652074d4_research.md`

## `sources/perfetto/src/base/intrusive_tree.cc`
- Purpose: red-black tree balancing/removal primitives for intrusive ordered tree container.
- Important symbols: rotations, `RBInsertColor`, `RBRemove`, `RBRemoveColor`, `RBNext`; node color enum and parent/left/right links come from header.
- Dependencies: none beyond `intrusive_tree.h`.
- Integration role: low-level algorithmic engine behind templated `IntrusiveTree`.
- Risks: algorithm assumes valid RB-tree invariants and non-null sibling paths in some branches; no augmentation logic is enabled despite commented hooks, so callers must not expect subtree metadata maintenance.
- Study notes: deletion path copies whole `RBNode` state via `*elm = *old`, then repairs surrounding parent/child pointers.
