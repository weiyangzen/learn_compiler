# Research: sources/llvm-project/llvm/utils/TableGen/Common/OptEmitter.h

Source group: `group-007279-446a7b2f6b65`
Grouped report: `Docs/researches/groups/group-007279-446a7b2f6b65_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Common/OptEmitter.h`
- Purpose: minimal declaration of the option-record ordering helper.
- Important symbols/configuration: single API `IsOptionRecordsLess(const Record *, const Record *)`.
- Dependencies: only forward-declares `Record`.
- Integration role: lets multiple emitters sort option records consistently without pulling implementation details into headers.
- Risks: none beyond the comparator contract; callers should use it consistently for stable ordering.
- Study notes: this file exists purely to expose the comparator.
