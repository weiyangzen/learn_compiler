# Research: sources/llvm-project/llvm/unittests/ExecutionEngine/JITLink/AArch32ErrorTests.cpp

Source group: `group-007241-7c11835fea5d`
Grouped report: `Docs/researches/groups/group-007241-7c11835fea5d_research.md`

## `sources/llvm-project/llvm/unittests/ExecutionEngine/JITLink/AArch32ErrorTests.cpp`
- **Purpose:** Focuses on AArch32 JITLink error handling and relocation range failures.
- **Important symbols/configuration:** Global graph/section helpers and fixture-local graph setup create synthetic blocks/symbols; tests cover `readAddend` on invalid generic edges, invalid ARM/Thumb opcodes, `applyFixup` failures for unsupported edge kinds/opcodes, and boundary checks for `Thumb_Call`/`Thumb_Jump24` including interworking requirements.
- **Dependencies:** `llvm/ExecutionEngine/JITLink/aarch32.h`, `LinkGraph`, `SymbolStringPool`, target parser, endian helpers, LLVM error matchers.
- **Integration role:** Defines negative-path behavior for AArch32 relocation decoding/fixup logic inside JITLink.
- **Risks:** Tight coupling to relocation ranges, opcode validation rules, and error substrings. File-scope globals make test state less isolated than purely fixture-local code.
- **Study notes:** Strong reference for branch-range semantics and ARM-vs-Thumb relocation constraints in JITLink.
