# Research: sources/mold/third-party/zstd/contrib/pzstd/utils/ScopeGuard.h

Source group: `group-007434-9840c6db60cc`
Grouped report: `Docs/researches/groups/group-007434-9840c6db60cc_research.md`

## `sources/mold/third-party/zstd/contrib/pzstd/utils/ScopeGuard.h`
- Purpose: simple dismissible RAII cleanup helper.
- Important symbols/deps: `ScopeGuard<Function>` and `makeScopeGuard()`.
- Risks/study notes: destructor is `noexcept` but executes arbitrary user code, so throwing cleanup lambdas would be problematic. This helper is heavily used to ensure queue/file cleanup in pzstd.
