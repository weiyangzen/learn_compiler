# Research: sources/llvm-project/llvm/runtimes/CMakeLists.txt

Source group: `group-006705-82aea94b77ae`
Grouped report: `Docs/researches/groups/group-006705-82aea94b77ae_research.md`

## `sources/llvm-project/llvm/runtimes/CMakeLists.txt`
- Purpose: orchestrates LLVM runtimes and builtins as external projects, including per-target builds, passthrough configuration, tests, install targets, and multilib generation.
- Key symbols/config: `COMMON_CMAKE_ARGS`, `get_compiler_rt_path`, `builtin_default_target`, `builtin_register_target`, `runtime_default_target`, `runtime_register_target`, target/test dependency assembly, and many `LLVM_*`/`RUNTIMES_*` knobs.
- Dependencies/integration: central glue between top-level LLVM, compiler-rt, libc++, openmp, flang-rt, libclc, builtins, and lit/test infrastructure.
- Risks/study notes: this file is highly stateful and target-matrix driven; Darwin checks, passthrough prefix rules, and custom target aliasing are all places where small changes can cause large build-graph regressions.
