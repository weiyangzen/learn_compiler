# Research: sources/perfetto/src/trace_redaction/trace_redaction_framework.h

Source group: `group-007544-0ec21bbf7208`
Grouped report: `Docs/researches/groups/group-007544-0ec21bbf7208_research.md`

## `sources/perfetto/src/trace_redaction/trace_redaction_framework.h`
- Purpose: core framework header defining redaction `Context`, primitive base classes, and helper structs for system/synthetic process state.
- Important symbols/configuration: `NormalizeUid`, `SystemInfo` synthetic tid/cpu tracking, `SyntheticProcess`, `Context::TracePacketMask`, `Context::FtraceEventMask`, `suspend_result_allow_list`, `timeline`, frame-cookie collections, `system_info`, `synthetic_process`, and `clock_converter`.
- Integration role: central contract between collectors, builders, and transforms. Comments explain the three pipeline phases and why state lives in `Context` instead of primitives.
- Dependencies: process/thread timeline, frame-cookie handling, `RedactorClockConverter`, pbzero `TracePacket`, flat sets, bitsets, and ownership-heavy `std::unique_ptr` state.
- Risks/study notes: many invariants are comment-only, especially uid normalization discipline and timeline mode transitions; misuse can silently produce undefined behavior because several transforms rely on prior builders/collectors rather than local revalidation.
