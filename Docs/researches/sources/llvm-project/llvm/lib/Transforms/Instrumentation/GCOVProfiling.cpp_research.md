# Research: sources/llvm-project/llvm/lib/Transforms/Instrumentation/GCOVProfiling.cpp

Source group: `group-006666-6b9e9613a8ba`
Grouped report: `Docs/researches/groups/group-006666-6b9e9613a8ba_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/GCOVProfiling.cpp`
Purpose: lowers LLVM IR into GCOV-compatible coverage artifacts. It emits `.gcno` notes from debug metadata and injects counter arrays plus runtime writeout/reset plumbing for `.gcda` emission.

Important symbols/configuration:
- `GCOVOptions::getDefault()` derives defaults from `-default-gcov-version` and `-gcov-atomic-counter`.
- `GCOVProfiler` owns module pass flow: `runOnModule`, `emitProfileNotes`, `AddFlushBeforeForkAndExec`, `insertCounterWriteout`, `insertReset`, `emitGlobalConstructor`, `emitModuleInitFunctionPtrs`.
- Data model types: `GCOVFunction`, `GCOVBlock`, `GCOVLines`, plus CFG-side `BBInfo` and `Edge`.
- File format tags/constants: `GCOV_TAG_FUNCTION`, `GCOV_TAG_BLOCKS`, `GCOV_TAG_ARCS`, `GCOV_TAG_LINES`, `GCOV_ARC_ON_TREE`.

Dependencies/integration:
- Relies on `llvm.dbg.cu` and `DISubprogram` / `DebugLoc` to map IR back to files and lines.
- Uses `BlockFrequencyInfo`, `BranchProbabilityInfo`, and `CFGMST` to choose which CFG edges need explicit counters.
- Inserts or references runtime entry points such as `llvm_gcov_init`, `llvm_gcda_start_file`, `llvm_gcda_emit_function`, `llvm_gcda_emit_arcs`, `llvm_gcda_summary_info`, `llvm_gcda_end_file`, `llvm_writeout_files`, `llvm_reset_counters`, and `__gcov_fork`.
- Special-cases XCOFF by emitting init function pointer data instead of a normal ctor call chain.

Risks:
- Coverage fidelity depends heavily on debug info quality; functions without usable line info are skipped.
- Scope-based EH is explicitly unsupported and silently skipped.
- `Funcs` and `FileChecksums` are accumulated at profiler object scope while iterating compile units; the visible code does not show per-CU clearing, so CU/file indexing is worth verifying when studying multi-CU modules.
- `insertCounterWriteout()` iterates `CountersBySP` for every CU file-info record in the visible code, which may be correct only if inputs are already CU-local; that assumption should be checked against the omitted setup.
- `fork`/`exec*` handling changes CFG by splitting blocks and disables MST optimization when present.

Study notes:
- The MST logic is the core optimization: tree edges are inferred, non-tree edges get counters.
- `EdgeDestinations` hashed via `JamCRC` becomes the GCOV CFG checksum/stamp.
- Counter instrumentation happens at `E.Place->getFirstInsertionPt()` and can use atomic or load/add/store updates.
- `mangleName()` shows how LLVM honors `llvm.gcov` metadata overrides before falling back to source filenames.
