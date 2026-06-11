# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/NVPTX/ptx-register-name.yaml

Source group: `group-006997-75fd351070bb`
Grouped report: `Docs/researches/groups/group-006997-75fd351070bb_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/NVPTX/ptx-register-name.yaml`
YAML/ELF test for decoding NVPTX virtual register names embedded in DWARF expression operands. It documents the packed-ASCII encoding scheme used by `NVPTXRegisterInfo::encodeRegisterForDwarf`, then emits `DW_OP_regx` for `%r1` and `%rd2` and `DW_OP_bregx` for `%rd25`, with `FileCheck` asserting pretty-printed register names instead of raw integers. Dependency is on `yaml2obj`, `llvm-dwarfdump`, and NVPTX-specific fallback logic in `DWARFExpressionPrinter`. Risk is backend-specific encoding drift: if the packing or fallback decoder changes, both bytes and expected text need coordinated updates.
