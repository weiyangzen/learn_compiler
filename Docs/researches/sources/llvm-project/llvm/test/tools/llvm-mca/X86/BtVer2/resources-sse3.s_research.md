# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/resources-sse3.s

Source group: `group-007101-ac6aca6d756c`
Grouped report: `Docs/researches/groups/group-007101-ac6aca6d756c_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/resources-sse3.s`
- Purpose: validates BtVer2 support for SSE3 horizontal arithmetic, duplicate-load/move helpers, `lddqu`, and privileged/wait-style instructions `monitor`/`mwait`.
- Important configuration/symbols: `monitor` and `mwait` are marked side-effecting with latency `100`; `lddqu` is modeled as a simple load; `movddup/movshdup/movsldup` are cheap shuffle-like ops.
- Dependencies/integration: covers both floating/vector execution and special architectural instructions. Resource pressure shows horizontal ops using `JFPA`/`JFPU0`, while `monitor`/`mwait` only hit the integer ALUs.
- Risks/study notes: `monitor`/`mwait` are unusual for `llvm-mca` microarchitectural modeling and are easy to regress if side-effect metadata changes. Good file for studying how “special” instructions are represented without deep semantic execution.
