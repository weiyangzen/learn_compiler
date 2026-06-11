# Research: sources/llvm-project/llvm/utils/llvm-test-mustache-spec/llvm-test-mustache-spec.cpp

Source group: `group-007293-f162c2e81485`
Grouped report: `Docs/researches/groups/group-007293-f162c2e81485_research.md`

## `sources/llvm-project/llvm/utils/llvm-test-mustache-spec/llvm-test-mustache-spec.cpp`
- Purpose: driver that runs mustache-spec JSON cases against LLVM’s `Mustache` renderer and reports successes, expected failures, and real failures.
- Important symbols/config: `XFailTestNames` maps spec filenames to known unsupported test names; `TestData`, `registerPartials`, `evaluateTest`, `runTest`, `ReportErrors`.
- Dependencies: LLVM `json`, `Mustache`, `CommandLine`, `MemoryBuffer`, `Error`, `Path`; spec JSON schema with `tests`, `template`, `expected`, `name`, `data`, optional `partials`.
- Integration role: conformance harness for Mustache support status inside LLVMSupport.
- Risks: `TestData` stores `StringRef` and `Value*` into the parsed JSON object; safe within `runTest`, but lifetime-bound to the owning `json::Value`. XFAIL list is static and filename-based, so spec updates require manual maintenance.
- Study notes: current expectations explicitly exclude dynamic names, inheritance, lambdas, and triple mustache support; an XFAIL that starts passing is reported as failure to force cleanup of the list.
