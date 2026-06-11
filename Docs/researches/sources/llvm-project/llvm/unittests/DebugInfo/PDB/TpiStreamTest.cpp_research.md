# Research: sources/llvm-project/llvm/unittests/DebugInfo/PDB/TpiStreamTest.cpp

Source group: `group-007241-7c11835fea5d`
Grouped report: `Docs/researches/groups/group-007241-7c11835fea5d_research.md`

## `sources/llvm-project/llvm/unittests/DebugInfo/PDB/TpiStreamTest.cpp`
- **Purpose:** Tests TPI stream type lookup APIs against a real `SimpleTest.pdb`.
- **Important symbols/configuration:** `getPdbPath` resolves test input; `openSimplePdb` loads file bytes into `PDBFile`, then parses headers and stream data; tests cover `getType`, `getTypeOrEmpty`, `tryGetType`, and `getTypeOrError` around known indices `0x1000`/`0x1001`.
- **Dependencies:** `PDBFile`, `TpiStream`, CodeView `TypeIndex`/`CVType`, filesystem/path support, test input discovery, and LLVM `Expected/Error`.
- **Integration role:** Validates actual on-disk PDB parsing rather than mocks, especially index bounds/error reporting for TPI type records.
- **Risks:** Relies on external fixture `SimpleTest.pdb`; if that fixture changes, type-index expectations and exact error strings may break. Error-message assertions are intentionally exact and brittle.
- **Study notes:** Good map of the TPI API surface and its three failure-reporting styles: sentinel invalid type, `optional`, and `Expected`.
