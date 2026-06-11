# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/resources-fsgsbase.s

Source group: `group-007145-8547c50f7438`
Grouped report: `Docs/researches/groups/group-007145-8547c50f7438_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/resources-fsgsbase.s`
Tests `rdfsbase`, `rdgsbase`, `wrfsbase`, and `wrgsbase` in 32- and 64-bit forms. Important assertions are that all of them are side-effecting, marked as both load/store-like in `llvm-mca`, and modeled with extreme 100-cycle latency and low throughput. Integration role is to ensure privileged/system-register style instructions are not treated like cheap integer moves. Risk/study note: these are abstraction-heavy models, so changes may reflect policy rather than measured hardware timing.
