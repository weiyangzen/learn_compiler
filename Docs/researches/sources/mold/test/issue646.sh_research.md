# Research: sources/mold/test/issue646.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/issue646.sh`
Purpose: regression for C++ exception handling with derived exception types and iostream output. Important symbols/config: class `Foo : std::runtime_error`, `do_throw()`, `catch (const Foo&)`, expected `error: exception`. Dependencies/integration: real-world bug repro flavor rather than minimal EH smoke. Risks/study notes: useful because RTTI/typeinfo and EH tables all participate.
