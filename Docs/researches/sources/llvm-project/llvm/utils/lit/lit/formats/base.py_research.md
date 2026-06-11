# Research: sources/llvm-project/llvm/utils/lit/lit/formats/base.py

Source group: `group-007291-f6d3aaba0251`
Grouped report: `Docs/researches/groups/group-007291-f6d3aaba0251_research.md`

## `sources/llvm-project/llvm/utils/lit/lit/formats/base.py`
Defines the minimal format abstraction and two common file-based implementations. `FileBasedTest` filters files by suffix/excludes and yields `lit.Test.Test`; `ExecutableTest` simply runs the discovered path and treats nonzero exit as failure. Risk: intentionally small API, so advanced formats must override discovery/execution carefully.
