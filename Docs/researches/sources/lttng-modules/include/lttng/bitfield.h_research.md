# Research: sources/lttng-modules/include/lttng/bitfield.h

Source group: `group-007303-6761360bc27f`
Grouped report: `Docs/researches/groups/group-007303-6761360bc27f_research.md`

## `sources/lttng-modules/include/lttng/bitfield.h`
- Endianness-aware bitfield read/write helper library, originally MIT-licensed and branded `_BABELTRACE_BITFIELD_H`, reused by LTTng.
- It builds a macro framework for safe bit masking and shifting: `_bt_cast_value_to_unsigned*`, `_bt_make_mask*`, `_bt_safe_lshift`, `_bt_safe_rshift`, then layered `_bt_bitfield_write_*` and `_bt_bitfield_read_*` implementations for little- and big-endian layouts.
- The file assumes two’s-complement signed integers and either arithmetic right shift or a compensating emulation path. It only supports value sizes up to 64 bits through the cast helpers.
- Public entry points are `bt_bitfield_write`, `bt_bitfield_write_le`, `bt_bitfield_write_be`, and matching read macros, selected by `__BYTE_ORDER` from `<lttng/endian.h>`.
- Integration role is binary-format serialization/deserialization, especially where fields are packed at bit granularity rather than byte boundaries.
- Risks/study notes: this is macro-heavy, branchy code with a lot of implicit invariants. The most important study points are sign-handling, partial-shift splitting, and how native-endian aliases intentionally map to byte-granular fallbacks on the opposite-endian helpers.
