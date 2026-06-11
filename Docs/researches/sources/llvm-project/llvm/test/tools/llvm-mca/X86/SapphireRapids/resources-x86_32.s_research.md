# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-x86_32.s

Source group: `group-007142-2bfdafcd12ea`
Grouped report: `Docs/researches/groups/group-007142-2bfdafcd12ea_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-x86_32.s`
Purpose: 32-bit-only Sapphire Rapids regression for obsolete or legacy x86 instructions that require an `i686` triple, plus `leave`.

Important symbols/configuration: `RUN` switches to `-mtriple=i686-unknown-unknown`; tested instructions are `aaa`, `aad`, `aam`, `aas`, `bound`, `daa`, `das`, `into`, `leave`, and `salc`. Many are marked side-effecting or given placeholder-like high latencies (`100`) and low throughput (`0.25`).

Dependencies/integration role: keeps `llvm-mca` output stable for legacy 32-bit encodings that still exist in the decoder/scheduler tables even if they are rarely performance-tuned on modern CPUs.

Risks: these are unusual instructions with likely synthetic or conservative modeling rather than realistic tuning, so they are sensitive to backend cleanup work; `leave` is the only instruction here with a richer memory/resource profile, while the others mostly act as legacy-presence checks.

Study notes: `bound` and `into` are flagged `U`; most instructions get a uniform “very slow/legacy” model, suggesting the main intent is consistency rather than cycle-accurate optimization; `leave` stands out with `4` uOps, `MayLoad`, and distributed pressure across execution, load, and a small port-11 component.
