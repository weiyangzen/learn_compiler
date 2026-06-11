# Research: sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/Inputs/strip-all-with-codesignature.yaml

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/Inputs/strip-all-with-codesignature.yaml`
- Purpose: Full Mach-O executable fixture used to test `--strip-all` behavior when a binary carries `LC_CODE_SIGNATURE` and related link-edit state. It includes multiple `LC_SEGMENT_64` segments, dyld info, symbol tables, export trie, indirect symbols, and code-signature-related load commands.
- Dependencies/integration/risk/study notes: Important configuration includes `LC_DYLIB_CODE_SIGN_DRS`, `LC_CODE_SIGNATURE`, `dataoff/datasize` values, and a populated `LinkEditData` block. The main risk area is synchronized rewriting of `__LINKEDIT`-backed metadata when symbols are stripped; this file is intentionally dense to catch offset recalculation bugs.
