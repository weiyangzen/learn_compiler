# Research: sources/llvm-project/llvm/lib/Target/Sparc/SparcTargetMachine.cpp

Source group: `group-006588-d613f749fc85`
Grouped report: `Docs/researches/groups/group-006588-d613f749fc85_research.md`

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcTargetMachine.cpp`
Purpose: target-machine entry point for SPARC codegen, target registration, per-function subtarget caching, code model selection, machine-function-info creation, and pass pipeline configuration.

Important symbols/configuration: `LLVMInitializeSparcTarget` registers `sparc`, `sparcv9`, and `sparcel` target machines plus SPARC passes. `getEffectiveRelocModel` defaults to `Static`; `getEffectiveSparcCodeModel` enforces no `Tiny`/`Kernel`, uses `Large` for JIT 64-bit, else `Small`/`Medium` based on PIC and bitness. `getSubtargetImpl` keys cache by `CPU + FS`, folds function attrs (`target-cpu`, `tune-cpu`, `target-features`, `use-soft-float`) into subtarget creation. `SparcPassConfig` adds atomic expansion, DAG ISel, optional branch relaxation, delay-slot filler, and several LEON errata/workaround passes.

Dependencies/integration: depends on `SparcMachineFunctionInfo`, `SparcTargetObjectFile`, `SparcTTI`, legacy pass IDs/factories, and target registration APIs. Pass ordering is backend-defining, especially delay slots before load/NOP/rounding/divsqrt fixups.

Risks: subtarget map key ignores `TuneCPU` in the cache key even though it is parsed, so functions differing only by `tune-cpu` could share a subtarget instance incorrectly based on visible code. Pre-emit pass sequencing is delicate and ABI/codegen-visible. Code-model policy hard-fails unsupported models instead of degrading.

Study notes: this is the best high-level backend pipeline summary in the subset. The attribute-driven subtarget creation and pass list are the main practical takeaways.
