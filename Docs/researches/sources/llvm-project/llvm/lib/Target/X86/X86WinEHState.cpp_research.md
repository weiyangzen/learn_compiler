# Research: sources/llvm-project/llvm/lib/Target/X86/X86WinEHState.cpp

Source group: `group-006636-19a902a14fa4`
Grouped report: `Docs/researches/groups/group-006636-19a902a14fa4_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86WinEHState.cpp`
Implements the IR pass that inserts Win32 x86 exception-registration records and explicit EH state stores for MSVC-style funclet personalities. It mutates functions so runtime handlers can track current EH state through the stack registration node chained at `fs:00`.

Main logic lives in `WinEHStateFnPassImpl`. `emitExceptionRegistrationRecord` builds personality-specific stack structs for C++ (`CXXExceptionRegistration`) or SEH (`SEHExceptionRegistration`), initializes saved ESP/state/LSDA/cookie data, links the node into `fs:00`, and emits unlink code before returns. `addStateStores` computes state numbers (`calculateSEHStateNumbers` / `calculateWinCXXEHStateNumbers`), infers block entry/exit states, inserts only needed state writes, and rewrites `_setjmp3` calls with personality-specific unwind restore parameters. `updateEspForInAllocas` refreshes saved ESP after dynamic allocas and `stackrestore`.

Dependencies span IR EH infrastructure (`EHPersonalities`, `WinEHFuncInfo`, funclet coloring, `Intrinsic::x86_seh_*`, `_setjmp3`, personality thunks). Integration role: this is a critical lowering step for 32-bit Windows EH correctness before later backend phases consume the annotated IR and `x86_seh_*` intrinsics.

Risks/study notes: the pass explicitly relies on IR-computed state numbering staying aligned with later machine-level EH numbering; the comment calls out unreachable-EH-pad deletion after this pass as a correctness hazard. State inference is conservative around EH pads and catch returns, so missed optimization is preferred over wrong state motion.
