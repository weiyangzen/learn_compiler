# Research: sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/large-ada-01.py

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/CodeGen/SystemZ/Large/large-ada-01.py`
Generates 35,000 external calls to bloat the z/OS ADA and then takes a function descriptor address, checking that the backend uses a large-offset retrieval sequence (`llilf` + `la`). Purpose is ABI-specific addressability under oversized descriptor areas.
