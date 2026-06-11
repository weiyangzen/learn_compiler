# Research: sources/perfetto/include/perfetto/ext/base/endian.h

Source group: `group-007461-f2770256ffd7`
Grouped report: `Docs/researches/groups/group-007461-f2770256ffd7_research.md`

## `sources/perfetto/include/perfetto/ext/base/endian.h`
- Little-endian-only byte-swap helpers `HostToBE*` and `BE*ToHost` using compiler builtins or MSVC intrinsics. It fails compilation on non-little-endian targets.
- Integration is binary encoding/decoding support. Risk is explicit portability limitation: big-endian architectures are unsupported by this header.
