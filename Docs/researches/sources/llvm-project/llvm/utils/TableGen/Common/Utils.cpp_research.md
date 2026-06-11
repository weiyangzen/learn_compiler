# Research: sources/llvm-project/llvm/utils/TableGen/Common/Utils.cpp

Source group: `group-007280-141752f6c529`
Grouped report: `Docs/researches/groups/group-007280-141752f6c529_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Common/Utils.cpp`
Purpose: shared utility for canonicalizing `Record` order and rejecting duplicate logical names.

Important symbols/configuration:
- `LessRecordFieldNameAndID` sorts by `Record` field `"Name"` and breaks ties with parse-order `getID()`.
- `sortAndReportDuplicates(MutableArrayRef<const Record *>, StringRef ObjectName)` sorts in place, then uses `std::adjacent_find` to detect duplicates.

Dependencies:
- `llvm/ADT/STLExtras.h` for `llvm::sort`
- `llvm/TableGen/Record.h`
- `llvm/TableGen/Error.h` for `PrintError`/`PrintFatalNote`

Integration role:
- Meant for TableGen backends that want deterministic output plus strong validation on duplicate `Name` fields.

Risks:
- Assumes every record has a usable `"Name"` field.
- Mutates the caller’s array ordering.

Study notes:
- Error reporting points at both duplicate sites: second definition as the primary error, first as a fatal note.
