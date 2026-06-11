# Research: sources/llvm-project/llvm/test/tools/llvm-gsymutil/ARM_AArch64/macho-gsym-merged-callsites-dsym.yaml

Source group: `group-007002-7091222c7ebe`
Grouped report: `Docs/researches/groups/group-007002-7091222c7ebe_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-gsymutil/ARM_AArch64/macho-gsym-merged-callsites-dsym.yaml`
Purpose: high-value regression for merged-function handling plus callsite propagation, using both YAML-supplied callsites and DWARF-derived callsites under `--merged-functions`. Important visible pieces are the source `merged_funcs_test.cpp`, the hand-authored `callsites.yaml`, the generation script showing `--icf=all --keep-icf-stabs`, and DWARF entries for merged copies, inlined frames, and one intentionally broken `DW_AT_LLVM_stmt_sequence = 0xFFFFFFFF`. Dependencies are `yaml2obj`, `llvm-gsymutil`, and `FileCheck`; integration role is end-to-end validation of identical-code folding, merged function filters during address lookup, inline attribution, and graceful fallback when stmt-sequence metadata is unusable. Risks/study notes: this is sensitive to merged-address aliasing and filter semantics, and it explicitly documents a current limitation around accurate DIE-based line resolution.
