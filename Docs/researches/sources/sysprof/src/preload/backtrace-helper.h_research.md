# Research: sources/sysprof/src/preload/backtrace-helper.h

Source group: `group-007637-5e495b8cb239`
Grouped report: `Docs/researches/groups/group-007637-5e495b8cb239_research.md`

## `sources/sysprof/src/preload/backtrace-helper.h`
- Inline helper for preload collectors that initializes libunwind caching and captures stack traces into Sysprof allocation records.
- Important ABI/tooling detail: on 64-bit builds it intentionally writes two discarded frames before the supplied address array to avoid extra copying, guarded by a static assert on `SysprofCaptureAllocation` layout.
- Risks/study notes: tightly coupled to `SysprofCaptureAllocation` binary layout and libunwind behavior; the 32-bit path falls back to an explicit temporary buffer and skip count.
