# Research: sources/llvm-project/llvm/lib/Target/XCore/XCoreTargetMachine.cpp

Source group: `group-006637-3203cf84a21b`
Grouped report: `Docs/researches/groups/group-006637-3203cf84a21b_research.md`

## `sources/llvm-project/llvm/lib/Target/XCore/XCoreTargetMachine.cpp`
Defines the XCore target machine, pass pipeline, and backend registration entry point. Key configuration helpers force `Reloc::Static` by default and restrict code model to `Small` or `Large`; `XCorePassConfig` adds atomic expansion, thread-local lowering before isel, DAG isel, and frame-to-args-offset elimination before emit. It depends on target info, object-file lowering, TTI, machine-function info, pass registry, and generated isel/asm-printer initialization. Risks/study notes: the JIT parameter is unused in this file; the pass pipeline makes the TLS-lowering pass and frame-to-args cleanup mandatory backend integration points.
