# Research: sources/perfetto/src/trace_processor/core/dataframe/adhoc_dataframe_builder_unittest.cc

Source group: `group-007497-454a74bb0e92`
Grouped report: `Docs/researches/groups/group-007497-454a74bb0e92_research.md`

## `sources/perfetto/src/trace_processor/core/dataframe/adhoc_dataframe_builder_unittest.cc`
- Tests builder behavior around string-null sentinel handling and dense-null leading-null cases.
- Important coverage: `StringPool::Id::Null()` being treated as a null string cell, emitted `_auto_id` column spec, and correct dense-null storage when nulls arrive before type inference.
- Dependencies: builder/dataframe/spec APIs, string pool/view, status matchers, gtest/gmock.
- Integration role: regression coverage for tricky builder edge cases, especially null/type-inference interactions.
- Risks/study notes: visible tests focus on a narrow slice of behavior; broader sort/duplicate/type-coercion behavior is not covered in this subset.
