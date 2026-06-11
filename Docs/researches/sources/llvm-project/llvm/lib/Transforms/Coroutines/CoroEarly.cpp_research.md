# Research: sources/llvm-project/llvm/lib/Transforms/Coroutines/CoroEarly.cpp

Source group: `group-006642-753262ed83ee`
Grouped report: `Docs/researches/groups/group-006642-753262ed83ee_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Coroutines/CoroEarly.cpp`
- Purpose: early module pass that lowers or normalizes selected coroutine intrinsics before frame construction and splitting.
- Important symbols: `Lowerer::lowerEarlyIntrinsics`, `lowerResumeOrDestroy`, `lowerCoroPromise`, `lowerCoroDone`, `setCannotDuplicate`, `declaresCoroEarlyIntrinsics`.
- Behavior: rewrites `coro.resume`/`coro.destroy` into indirect calls via `coro.subfn.addr`; lowers `coro.promise` to a fixed pointer offset based on a mock frame prefix; lowers `coro.done` into a null-check of the frame’s resume slot; marks sensitive intrinsics `NoDuplicate`; patches `coro_free` token operands to reference the real `coro.id`; removes `noalias` from args if any suspend exists.
- Dependencies: `CoroInternal.h`, coroutine shape/instruction classes, IR builders.
- Integration role: canonicalization stage that prepares coroutine IR for later splitting and devirtualization-sensitive transforms.
- Risks: `lowerCoroPromise` hardcodes the conceptual frame prefix as two function pointers plus aligned promise; if ABI header layout changes, this logic must stay aligned. `report_fatal_error` on multiple `coro.begin`s enforces strict frontend invariants.
- Study notes: this pass is where presplit-coroutine state is established for retcon/async IDs and where switch ABI pre-split IDs get `setCoroutineSelf()`.
