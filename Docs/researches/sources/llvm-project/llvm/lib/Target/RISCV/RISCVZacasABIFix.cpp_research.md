# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVZacasABIFix.cpp

Source group: `group-006578-f79d87ec7df7`
Grouped report: `Docs/researches/groups/group-006578-f79d87ec7df7_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVZacasABIFix.cpp`
- Purpose: IR `FunctionPass` that inserts a leading `fence seq_cst` before `atomic cmpxchg` when Zacas is enabled and the failure ordering is `SequentiallyConsistent`.
- Key symbols: `RISCVZacasABIFix`, `visitAtomicCmpXchgInst`, `runOnFunction`; implemented with `InstVisitor` and `IRBuilder`.
- Dependencies/integration: requires `TargetPassConfig` to fetch `RISCVTargetMachine`/`RISCVSubtarget`; preserves CFG and runs only when `hasStdExtZacas()` is true.
- Risks/study notes: deliberately narrow ABI fix; only failure ordering is checked, not success ordering, because the comment says this covers a hook gap in `AtomicExpandPass`. Good file to study for backend IR-level ABI patches.
