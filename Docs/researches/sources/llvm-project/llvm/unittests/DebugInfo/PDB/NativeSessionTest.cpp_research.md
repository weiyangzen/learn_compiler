# Research: sources/llvm-project/llvm/unittests/DebugInfo/PDB/NativeSessionTest.cpp

Source group: `group-007240-c57db2571383`
Grouped report: `Docs/researches/groups/group-007240-c57db2571383_research.md`

## `sources/llvm-project/llvm/unittests/DebugInfo/PDB/NativeSessionTest.cpp`
- Purpose: smoke and behavioral tests for `NativeSession` loading from EXE/PDB, erroring on non-PDB input, load-address mutation, VA/RVA to section-offset mapping, and module-index lookups across section-contribution gaps.
- Important symbols: `getExePath`, `NativeSession::searchForPdb`, `NativeSession::createFromPdbPath`, `pdb::loadDataForEXE`, `addressForVA`, `moduleIndexForSectOffset`, `moduleIndexForVA`, `getVAFromSectOffset`.
- Dependencies/integration: uses real `SimpleTest.exe/.pdb` inputs and the full native PDB reader stack through `IPDBSession`.
- Risks: address/section expectations are fixture- and linker-layout-specific; if the generated `SimpleTest` binary changes, these hard-coded offsets will drift.
- Study notes: gap test is particularly informative because it forces section-contribution population by symbol lookup before querying module ownership.
