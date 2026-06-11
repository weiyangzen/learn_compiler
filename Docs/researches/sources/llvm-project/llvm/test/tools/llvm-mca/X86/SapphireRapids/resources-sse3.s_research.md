# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-sse3.s

Source group: `group-007142-2bfdafcd12ea`
Grouped report: `Docs/researches/groups/group-007142-2bfdafcd12ea_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-sse3.s`
Purpose: regression for the small SSE3 instruction set on Sapphire Rapids: add-sub variants, horizontal add/sub, `lddqu`, duplication/shuffle helpers, and the legacy `monitor`/`mwait` pair.

Important symbols/configuration: same test harness; instruction set is intentionally narrow. `CHECK` highlights that `hadd*`/`hsub*` are much heavier than `addsub*`, `lddqu` is a load-only form, and `monitor`/`mwait` are marked side-effecting with very high modeled cost.

Dependencies/integration role: ensures Sapphire Rapids scheduling data covers these less-common SSE3 instructions and keeps their special semantics stable in `llvm-mca` output.

Risks: `monitor` and `mwait` are architectural oddities with side effects and outsized modeled latency/uOp counts; horizontal ops have distinct costs from regular packed arithmetic, so accidental reuse of generic ALU models would show up here. Because the file is small, even one scheduler tweak causes obvious failures.

Study notes: `hadd*`/`hsub*` are modeled as multi-uop, throughput-2.00 operations centered on port 5, unlike cheaper `addsub*`; `movddup` uses only shuffle resources, while `movshdup`/`movsldup` split between ports 1 and 5; `lddqu` behaves like a pure load with the standard load-port footprint.
