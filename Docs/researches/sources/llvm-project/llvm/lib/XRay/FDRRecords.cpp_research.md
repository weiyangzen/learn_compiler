# Research: sources/llvm-project/llvm/lib/XRay/FDRRecords.cpp

Source group: `group-006705-82aea94b77ae`
Grouped report: `Docs/researches/groups/group-006705-82aea94b77ae_research.md`

## `sources/llvm-project/llvm/lib/XRay/FDRRecords.cpp`
- Purpose: provides `apply()` dispatch for each FDR record type and stringification for `RecordKind`.
- Key symbols/config: one-line `apply(RecordVisitor&)` implementations and `Record::kindToString`.
- Dependencies/integration: core visitor plumbing used by all producers, consumers, verifiers, printers, and expanders.
- Risks/study notes: low algorithmic complexity, but every new record type must be wired through both visitor dispatch and `kindToString` to keep diagnostics complete.
