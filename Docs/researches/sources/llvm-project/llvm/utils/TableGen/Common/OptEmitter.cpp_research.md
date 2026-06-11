# Research: sources/llvm-project/llvm/utils/TableGen/Common/OptEmitter.cpp

Source group: `group-007279-446a7b2f6b65`
Grouped report: `Docs/researches/groups/group-007279-446a7b2f6b65_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Common/OptEmitter.cpp`
- Purpose: defines ordering for TableGen `Option` records before emission.
- Important symbols/configuration: `IsOptionRecordsLess` sorts by sentinel status, then option name via `StrCmpOptionName`, then prefixes via `StrCmpOptionPrefixes`, then kind precedence; equivalent options trigger diagnostics and `PrintFatalError`.
- Dependencies: `OptEmitter.h`, `OptionStrCmp`, `Record`, and TableGen error reporting.
- Integration role: provides deterministic and validated option ordering for backends that emit command-line option tables.
- Risks: equivalence is treated as fatal only when precedence and prefixes match after prior comparisons; malformed record schemas for `Kind`, `Sentinel`, `Precedence`, `Prefixes`, or `Name` would surface here as hard failures.
- Study notes: small but important for reproducible emission and duplicate detection.
