# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-xsave.s

Source group: `group-007158-7cfb4bc1d26b`
Grouped report: `Docs/researches/groups/group-007158-7cfb4bc1d26b_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-xsave.s`
- Purpose: a focused Zen 1 regression test for XSAVE-family/system state instructions under `llvm-mca`.
- Important content: only five mnemonics are covered: `xgetbv`, `xrstor`, `xrstors`, `xsave`, and `xsetbv`. All are checked as single-uop, `Latency=100`, `RThroughput=0.25`, side-effecting (`U`) instructions, with memory forms marked as both load and store where applicable.
- Dependencies/configuration: `RUN` uses the same `-mcpu=znver1 -instruction-tables` setup as the other resource tests. Resource tables are still emitted, but the expected resource pressure is entirely zeroed out.
- Integration role: this is a narrow golden test ensuring that privileged architectural-state instructions remain modeled and printable in a consistent way even if they are not decomposed into meaningful Zen resource usage.
- Risks/study notes: because all resource pressure is zero and latency is the generic `100`, this file is mostly a presence/shape check. If scheduling data becomes more detailed later, this test will need synchronized updates.
