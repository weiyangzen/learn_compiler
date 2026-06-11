# Research: sources/llvm-project/llvm/unittests/ExecutionEngine/MCJIT/MCJITMultipleModuleTest.cpp

Source group: `group-007241-7c11835fea5d`
Grouped report: `Docs/researches/groups/group-007241-7c11835fea5d_research.md`

## `sources/llvm-project/llvm/unittests/ExecutionEngine/MCJIT/MCJITMultipleModuleTest.cpp`
- **Purpose:** Tests MCJIT behavior when one `ExecutionEngine` owns multiple modules with cross-module calls and globals.
- **Important symbols/configuration:** Built on `MCJITTestBase`; helper checkers execute function pointers for add/accumulate semantics; cases cover two-module and three-module call graphs, external references across modules, consecutive call chains, global variable lookup/access, and `FindFunctionNamed`.
- **Dependencies:** `MCJIT.h`, shared test base helpers from an unavailable file, GoogleTest.
- **Integration role:** Defines supported and unsupported multi-module MCJIT behaviors, including some known-failing recursive cross-module scenarios that remain enabled but marked FIXME.
- **Risks:** Several tests document unsupported behavior but still execute; failures likely reflect MCJIT limitations rather than recent regressions. Some functionality depends on unseen helpers in `MCJITTestBase`.
- **Study notes:** Read as behavioral documentation for MCJIT’s module-linking model more than as isolated algorithm tests.
