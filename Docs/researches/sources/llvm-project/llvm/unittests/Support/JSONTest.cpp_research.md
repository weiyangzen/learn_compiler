# Research: sources/llvm-project/llvm/unittests/Support/JSONTest.cpp

Source group: `group-007258-55bc7296aef9`
Grouped report: `Docs/researches/groups/group-007258-55bc7296aef9_research.md`

## `sources/llvm-project/llvm/unittests/Support/JSONTest.cpp`
- Purpose: extensive tests for LLVM JSON value model, parsing, pretty-printing, UTF-8 validation/fixing, numeric preservation, object/array mutation, typed deserialization, streaming writer, and path-based error reporting.
- Important symbols: `json::Value`, `Object`, `Array`, `parse`, `fromJSON`, `ObjectMapper`, `Path::Root`, `OStream`, helpers `s()`/`sp()`, and custom `CustomStruct`.
- Dependencies: `llvm/Support/JSON.h`, `raw_ostream`, LLVM error matchers, `gtest`, `gmock`.
- Integration role: defines wire-format behavior and diagnostics for all LLVM subsystems using this JSON layer, including integer-vs-double storage rules and canonical object-key ordering.
- Risks/study notes: behavior differs in debug for invalid UTF-8 emission; integer round-tripping intentionally preserves exact `int64_t`/`uint64_t` where possible; `Path` error-context dumping is a key diagnostic surface.
