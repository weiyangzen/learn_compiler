# Research: sources/sysprof/src/libsysprof-capture/sysprof-capture-types.h

Source group: `group-007632-1b9801b92815`
Grouped report: `Docs/researches/groups/group-007632-1b9801b92815_research.md`

## `sources/sysprof/src/libsysprof-capture/sysprof-capture-types.h`
- Purpose: defines the binary capture format ABI: file header, frame header, per-frame payload structs, frame type enum, counters, DBus flags, and callback typedefs.
- Important symbols/configuration: `SYSPROF_CAPTURE_MAGIC`, `SYSPROF_CAPTURE_ALIGN`, `SYSPROF_CAPTURE_JITMAP_MARK`, `SysprofCaptureFrameType`, packed/aligned structs such as `SysprofCaptureFileHeader`, `SysprofCaptureFrame`, `SysprofCaptureSample`, `SysprofCaptureAllocation`, `SysprofCaptureDBusMessage`, and `SysprofCaptureStat`.
- Dependencies/integration: depends on `sysprof-clock.h` for timestamp macro expansion and on `sysprof-macros.h` for static asserts/declarations. These layouts are consumed by both writer and collector, and must match reader decoding exactly.
- Risks/study notes: this file is effectively the on-disk ABI contract. Use of bitfields plus packed structs is portability-sensitive across compilers/endian conventions; static asserts only lock sizes/offset alignment, not bitfield encoding semantics. Flexible-array payloads mean frame length validation is critical in reader code.
