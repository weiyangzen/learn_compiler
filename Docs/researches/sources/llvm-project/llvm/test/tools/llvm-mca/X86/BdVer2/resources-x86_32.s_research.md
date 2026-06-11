# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-x86_32.s

Source group: `group-007093-96cd76ee06a6`
Grouped report: `Docs/researches/groups/group-007093-96cd76ee06a6_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-x86_32.s`
- Purpose: 32-bit-only BdVer2 test for legacy or unusual x86 instructions that require `i686` mode.
- Key configuration: uses `-mtriple=i686-unknown-unknown` instead of `x86_64`; still targets `-mcpu=bdver2` and `-instruction-tables`.
- Important symbols/data: covers `aaa/aad/aam/aas`, `bound`, `daa/das`, `into`, `leave`, and `salc`; most are modeled with placeholder-like latency `100`, while `leave` is the only ordinary load-marked instruction here.
- Dependencies/integration: specifically checks 32-bit decoding and legacy-instruction modeling that would not be available or meaningful in the 64-bit test files.
- Notable patterns: most ops are single-uop EX-only with huge latency stand-ins; `bound`, `into`, and `salc` are marked with side effects/unsupported semantics; `leave` is modeled as a normal memory-reading stack-frame teardown.
- Risks/study notes: this file looks less about realistic performance and more about stable handling of archaic instructions in `llvm-mca`; the `100`-cycle values should be treated as conservative placeholders rather than tuned microarchitectural claims.
