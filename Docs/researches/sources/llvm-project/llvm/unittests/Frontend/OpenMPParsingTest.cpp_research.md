# Research: sources/llvm-project/llvm/unittests/Frontend/OpenMPParsingTest.cpp

Source group: `group-007245-c18cda641393`
Grouped report: `Docs/researches/groups/group-007245-c18cda641393_research.md`

## `sources/llvm-project/llvm/unittests/Frontend/OpenMPParsingTest.cpp`
- Purpose: unit-tests string/enumeration parsing helpers in `llvm/Frontend/OpenMP/OMPConstants.h`, especially directive/clause name lookup and version-gated legality checks.
- Important symbols: `getOpenMPDirectiveKind`, `getOpenMPDirectiveName`, `getOpenMPClauseKind`, `getOpenMPClauseName`, `isAllowedClauseForDirective`, `getOrderKind`, `getProcBindKind`, `getScheduleKind`, plus enum values like `OMPD_for`, `OMPC_schedule`, `OMP_ORDER_concurrent`.
- Dependencies: only OpenMP frontend constants/parsers and `gtest`; this is a narrow API contract test, not a parser integration test.
- Integration role: guards the string tables and spec-version behavior that frontend code likely uses when decoding pragma text or semantic metadata.
- Risks: coverage is intentionally selective; only a few directives/clauses are checked, and version handling is exercised only for `order` on `for` across 3.0/4.5/5.0/5.1.
- Study notes: `FallbackVersion` is used for reverse name lookup, and unknown inputs are expected to round-trip to `"unknown"` rather than error.
