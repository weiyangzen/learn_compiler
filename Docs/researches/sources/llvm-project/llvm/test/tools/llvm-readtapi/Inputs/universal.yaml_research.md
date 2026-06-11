# Research: sources/llvm-project/llvm/test/tools/llvm-readtapi/Inputs/universal.yaml

Source group: `group-007189-970d38f22013`
Grouped report: `Docs/researches/groups/group-007189-970d38f22013_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readtapi/Inputs/universal.yaml`
Purpose: Fat Mach-O fixture with two slices to test universal-binary traversal.

Important symbols/configuration: Fat header contains 32-bit ARM (`cputype 0xC`, subtype 9) and 64-bit ARM (`0x0100000C`) dylib slices. Both export `_foo` and use `@rpath/libfoo.dylib` as install name; the 64-bit slice additionally loads `libSystem.B.dylib`.

Dependencies: Slice-local Mach-O load commands; export trie is the main API-bearing structure.

Integration role: Verifies `llvm-readtapi` can walk fat headers, parse per-slice metadata, and merge or select exported APIs consistently across architectures.

Risks: Slice asymmetry is intentional; code assuming identical load-command sets across slices may fail. Offsets and alignments in the fat header are part of the test surface.

Study notes: Focus on fat header, slice architecture tuples, and identical `_foo` export across both slices.
