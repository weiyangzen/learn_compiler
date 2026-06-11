# Research: sources/perfetto/src/trace_redaction/trace_redactor.h

Source group: `group-007544-0ec21bbf7208`
Grouped report: `Docs/researches/groups/group-007544-0ec21bbf7208_research.md`

## `sources/perfetto/src/trace_redaction/trace_redactor.h`
- Purpose: declares the `TraceRedactor` coordinator and its primitive-registration API.
- Important symbols: `emplace_collect`, `emplace_build`, `emplace_transform`, `Config{verify=true}`, and `CreateInstance`.
- Integration role: acts as a lightweight pipeline container; callers can assemble custom pipelines or use the default factory.
- Dependencies: owns vectors of primitive base-class pointers and works on `trace_processor::TraceBlobView`.
- Study notes/risk: header documents a private `Build(Context*)` method, but visible implementation does not define/use it as a separate step; template registration does no compile-time concept checking beyond required inheritance at instantiation.
