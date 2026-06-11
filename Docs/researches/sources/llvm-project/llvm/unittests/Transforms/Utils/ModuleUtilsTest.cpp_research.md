# Research: sources/llvm-project/llvm/unittests/Transforms/Utils/ModuleUtilsTest.cpp

Source group: `group-007270-3fc14ead2d0d`
Grouped report: `Docs/researches/groups/group-007270-3fc14ead2d0d_research.md`

## `sources/llvm-project/llvm/unittests/Transforms/Utils/ModuleUtilsTest.cpp`
Purpose: covers module-global list utilities for `llvm.used`, `llvm.compiler.used`, and ctor/dtor arrays. Important symbols are `appendToCompilerUsed`, `appendToUsed`, `appendToGlobalCtors/Dtors`, `transformGlobalCtors/Dtors`, plus helper `getListSize`; the parameterized test shares logic across ctors and dtors. Integration role is ensuring these APIs create or rewrite appending globals with the expected `{ priority, function, data }` element layout. Risks/study notes: tests check size and some field values but not linkage/section nuances; they are a good source for the exact IR shape these helpers expect.
