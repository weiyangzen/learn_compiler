# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/COFF/Inputs/file-aux-record.yaml

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/COFF/Inputs/file-aux-record.yaml`
- Purpose: Minimal COFF object with a `.file` symbol carrying a long filename auxiliary record, plus an `@comp.id` static symbol. It supports tests around symbol-table printing of file aux records.
- Dependencies/integration/risk/study notes: Key fields are `StorageClass: IMAGE_SYM_CLASS_FILE` and `File: eighteen-chars.obj`, which forces long-name handling. Good study example for COFF aux-symbol schema rather than executable content.
