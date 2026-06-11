# Research: sources/llvm-project/llvm/unittests/Target/WebAssembly/WebAssemblyExceptionInfoTest.cpp

Source group: `group-007265-df819e1f8606`
Grouped report: `Docs/researches/groups/group-007265-df819e1f8606_research.md`

## `sources/llvm-project/llvm/unittests/Target/WebAssembly/WebAssemblyExceptionInfoTest.cpp`
Purpose: validates `WebAssemblyExceptionInfo` nesting and region mapping on synthetic MIR CFGs with landing pads. Important symbols are `createTargetMachine`, `parseMIR`, two large MIR fixtures, explicit recomputation of `MachineDominatorTree` and `MachineDominanceFrontier`, `WEI.recalculate`, and assertions on `getExceptionFor`, `getEHPad`, parent exception, and depth. Dependencies include MIR parser, machine dominance analyses, `MachineModuleInfo`, and WebAssembly target initialization. Integration role: protects machine-level exception-structure analysis that later EH lowering/CFG transforms depend on. Risks/study notes: the tests pin exact nesting trees and block-number identities, so MIR fixture edits or block renumbering are high-maintenance.
