# Research: sources/llvm-project/llvm/unittests/Support/VirtualOutputBackendsTest.cpp

Source group: `group-007262-a9e011035254`
Grouped report: `Docs/researches/groups/group-007262-a9e011035254_research.md`

## `sources/llvm-project/llvm/unittests/Support/VirtualOutputBackendsTest.cpp`
Purpose: end-to-end and parametrized tests for concrete/adaptor output backends, including null, on-disk, filtering, mirroring, hashing, append, atomic temp-file flows, and concurrent hashing.

Important symbols/configuration:
- `OutputBackendProvider` abstracts backend-specific expectations; `BackendTest` runs the same keep/discard/create-directory cases across providers.
- `NullOutputBackendProvider` models sink behavior; `OnDiskOutputBackendProvider` inspects real filesystem state.
- `OnDiskFile` encapsulates output-path parsing, temp-file discovery (`<stem>-*.<ext>.tmp`), UID/content checks.
- `OnDiskOutputBackendProvider::shouldUseTemporaries()` derives temp-file expectations from `OutputConfig::getAtomicWrite()` and `OnDiskOutputBackend::OutputSettings::UseTemporaries`.
- Backend generator variants: default on-disk, disable remove-on-signal, disable temporaries.
- Adaptor-specific helpers/classes: `AbsolutePathBackend`, `LikeNullOutputBackend`, `StringErrorBackend`.

Dependencies:
- `VirtualOutputBackends.h`, `HashingOutputBackend.h`, `BLAKE3.h`, `ThreadPool.h`, `MemoryBuffer.h`, raw streams, and test error matchers.
- Real filesystem behavior is part of the assertions; Windows/non-Windows UID semantics are explicitly split.

Integration role:
- Establishes backend contract for `keep()`, `discard()`, flushing, proxy streams, missing-directory handling, temp-file lifetime, append mode, and `OnlyIfDifferent`.
- Confirms adaptors:
  - `makeFilteringOutputBackend` can suppress creation while still returning usable `OutputFile`.
  - `makeMirroringOutputBackend` writes identical data/pwrite updates to both sides and optimizes null-backend cases.
  - `HashingOutputBackend` hashes final byte content consistently, including parallel writes from multiple threads.

Risks:
- UID-based assertions are host-dependent; Windows rename/overwrite behavior forces content-based validation instead.
- Temp-file discovery relies on a naming pattern; changing temp naming in the implementation would break provider checks.
- `KeepMissingDirectoryNoImply` assumes some backends reject missing directories; only providers advertising that behavior run the negative test.
- Mirroring error precedence is left-biased in create failure tests: first backend error wins.

Study notes:
- This file is the best specification of actual output-backend side effects.
- Read the parametrized `BackendTest` first, then `OnDiskOutputBackendProvider` helper methods to see exactly what “created”, “flushed”, “kept”, and “discarded” mean operationally.
- The hashing tests imply content-based normalization over streamed writes and `pwrite`, plus thread-safe file-hash recording.
