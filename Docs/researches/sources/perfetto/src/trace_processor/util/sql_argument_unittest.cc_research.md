# Research: sources/perfetto/src/trace_processor/util/sql_argument_unittest.cc

Source group: `group-007541-d8ea94f6f120`
Grouped report: `Docs/researches/groups/group-007541-d8ea94f6f120_research.md`

## `sources/perfetto/src/trace_processor/util/sql_argument_unittest.cc`
- Purpose: tests name validation, type parsing, type-to-`SqlValue` mapping, and textual argument-definition parsing.
- Important symbols: helpers `ParseArgsSuccessfully` and `ParseArgsWithFailure` keep the tests focused on contract outcomes.
- Dependencies: GTest/GMock, `SqlValue`, and Perfetto status.
- Integration role: confirms the accepted type vocabulary and the canonical `$name` storage transformation performed by `ParseArgumentDefinitions`.
- Risks: there is no test for `Type::kAny`, variadic arguments, or `SerializeArguments`, so those behaviors are currently specified only by implementation/header comments.
- Study notes: accepted spellings are case-insensitive; invalid separators like `-` and `#` are explicitly rejected in names.
