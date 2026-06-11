# Research: sources/mold/test/relocatable-c++.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/relocatable-c++.sh`
Purpose: tests relocatable linking of C++ objects containing templates and constructors. Important symbols/config: `baz()` instantiates `Foo<int>` and `Bar<int>`, later linked with definitions of `hello/world`; final runtime prints “Hello world”. Dependencies/integration: `-r` with C++ codegen artifacts. Risks/study notes: good proof that relocatable outputs preserve needed C++ semantics.
