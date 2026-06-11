# Research: sources/llvm-project/llvm/unittests/Support/MustacheTest.cpp

Source group: `group-007259-7177b81ed032`
Grouped report: `Docs/researches/groups/group-007259-7177b81ed032_research.md`

## `sources/llvm-project/llvm/unittests/Support/MustacheTest.cpp`
- Purpose: large spec-style conformance suite for LLVM’s Mustache renderer across interpolation, sections, inverted sections, partials, lambdas, comments, delimiter changes, whitespace, dotted names, and implicit iterators.
- Important symbols/configuration: `mustache::Template`, `MustacheContext`, `registerPartial`, `registerLambda`, `Lambda`, `SectionLambda`, JSON `Value/Object/Array`, plus allocator plumbing `BumpPtrAllocator` and `StringSaver`.
- Dependencies: `llvm/Support/Mustache.h`, `raw_ostream.h`, `llvm::json`, `gtest`.
- Integration role: acts as the main behavior contract for LLVM’s Mustache implementation, including repeated renderability, recursive partials, HTML escaping, section truthiness rules, and delimiter inheritance.
- Risks: the “XFAIL” comment for triple-mustache says assertions were inverted to `EXPECT_NE`, but the visible tests use `EXPECT_EQ`; that comment is stale or the feature status changed. The file is exhaustive on functional cases but still only asserts rendered strings, not parser internals or performance.
- Study notes: visible truthiness rules are important: `nullptr` and empty arrays are falsey, empty objects are treated truthy here; lambdas can trigger a second render pass on returned template text.
