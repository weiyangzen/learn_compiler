# Research: sources/llvm-project/llvm/utils/testgen/mc-bundling-x86-gen.py

Source group: `group-007294-f01713591cf4`
Grouped report: `Docs/researches/groups/group-007294-f01713591cf4_research.md`

## `sources/llvm-project/llvm/utils/testgen/mc-bundling-x86-gen.py`
- Purpose: auto-generates an exhaustive x86 MC test for bundle-lock alignment and optional `align_to_end` behavior.
- Key symbols/config: `BUNDLE_SIZE_POW2=4` drives `.bundle_align_mode`; `generate()` iterates every instruction length and offset within a bundle, emits `.bundle_lock` sequences, and generates matching FileCheck lines.
- Dependencies / risks / study notes: standalone Python generator with no LLVM imports; the emitted checks encode the expected NOP padding logic directly, so maintenance means regenerating when MC semantics change.
