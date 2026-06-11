# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/resources-x86_64.s

Source group: `group-007115-537eedb7bb65`
Grouped report: `Docs/researches/groups/group-007115-537eedb7bb65_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/resources-x86_64.s`

Purpose: broad Haswell resource-model sweep for scalar/legacy x86-64 instructions. It acts like a catalog test for arithmetic, bit-test, string, flag, I/O, rotate/shift, multiply/divide, compare-exchange, setcc, atomic/`lock`, and system instructions.

Important symbols/configuration: `RUN:` pins `x86_64` + Haswell + `-instruction-tables`. Coverage is organized by opcode families and operand variants: register, immediate, memory, and `lock`-prefixed forms. Checks verify uOps, latency, reciprocal throughput, load/store flags, side-effect marker `U`, total resource pressure, and detailed port pressure.

Dependencies/integration role: this is a high-surface regression file for the Haswell scheduler model and `llvm-mca` textual emission. It cross-checks that related encodings stay internally consistent, e.g. reg-reg vs reg-mem vs mem-reg, plain vs `lock`, and width variants (`b/w/l/q`).

Risks/study notes: the file is huge and mechanically generated, so any scheduler change can create very noisy diffs. It shows several modeling patterns worth studying: memory RMW ops expand to load+store pressure; many `lock` forms currently match non-`lock` resource rows; divide/idiv and privileged/I/O instructions get extreme latencies or side-effect tagging; zero-latency is not used here for ordinary ALU ops, so this file is about baseline instruction tables, not renamer special cases.
