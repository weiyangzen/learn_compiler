# Research: sources/llvm-project/llvm/unittests/DebugInfo/PDB/CMakeLists.txt

Source group: `group-007240-c57db2571383`
Grouped report: `Docs/researches/groups/group-007240-c57db2571383_research.md`

## `sources/llvm-project/llvm/unittests/DebugInfo/PDB/CMakeLists.txt`
- Purpose: build definition for `DebugInfoPDBTests`.
- Important configuration: links `DebugInfoCodeView`, `DebugInfoMSF`, `DebugInfoPDB`; includes input-file-aware tests such as `NativeSessionTest.cpp`, `PDBApiTest.cpp`, `PublicsStreamTest.cpp`, `TpiStreamTest.cpp`.
- Dependencies/integration: this suite sits above MSF and CodeView layers, reflecting that PDB tests need both container and symbol-format support.
- Risks/study notes: use of `add_llvm_unittest_with_input_files` means repository test data is part of the contract; fixture drift can be as important as code drift.
