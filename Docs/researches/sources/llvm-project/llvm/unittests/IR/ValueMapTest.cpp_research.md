# Research: sources/llvm-project/llvm/unittests/IR/ValueMapTest.cpp

Source group: `group-007251-75935e83d3c2`
Grouped report: `Docs/researches/groups/group-007251-75935e83d3c2_research.md`

## `sources/llvm-project/llvm/unittests/IR/ValueMapTest.cpp`
- Purpose: verifies `ValueMap` semantics as a RAUW/deletion-aware associative container over `Value*`-like keys.
- Important symbols/configuration: typed test suite runs the same scenarios for `Value`, `Instruction`, and `const Instruction` keys. Custom configs (`LockMutex`, `NoFollow`, `CountOps`, `ModifyingConfig`) test mutex locking, disabling RAUW following, callback accounting, and safe self-modification during callbacks.
- Dependencies/integration/risk/study notes: this covers default collision behavior, iterator behavior, range insertion, and lifecycle hooks from `ValueMapConfig`. The callback/self-modification tests are the key safety net; `ValueMap` is easy to break if erase/retarget logic assumes callbacks cannot mutate the map.
