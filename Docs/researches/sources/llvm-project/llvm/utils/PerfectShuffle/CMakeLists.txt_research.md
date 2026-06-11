# Research: sources/llvm-project/llvm/utils/PerfectShuffle/CMakeLists.txt

Source group: `group-007273-61e102f40701`
Grouped report: `Docs/researches/groups/group-007273-61e102f40701_research.md`

## `sources/llvm-project/llvm/utils/PerfectShuffle/CMakeLists.txt`
- Purpose: declares the `llvm-PerfectShuffle` utility target from `PerfectShuffle.cpp`.
- Important configuration: a single `add_llvm_utility` invocation; no extra libraries are linked here.
- Integration role: build hook for a standalone code-generation helper that emits shuffle tables used elsewhere in LLVM backends.
- Risks/study notes: target name includes `llvm-` prefix, unlike some utilities nearby; consumers should not infer naming consistency across utils from this directory alone.
