# Research: sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/debug-instrref-brct.py

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/debug-instrref-brct.py`
Prints MIR directly to test the `systemz-long-branch` pass while preserving instruction-reference debug substitutions. Key symbols are MIR `debug-instr-number` tags and the expected `debugValueSubstitutions` mapping from original `BRCT` operands to relaxed `AHI`/`BRCL`; this is integration coverage for debug-info repair during branch expansion.
