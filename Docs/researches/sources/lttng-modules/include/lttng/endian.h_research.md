# Research: sources/lttng-modules/include/lttng/endian.h

Source group: `group-007303-6761360bc27f`
Grouped report: `Docs/researches/groups/group-007303-6761360bc27f_research.md`

## `sources/lttng-modules/include/lttng/endian.h`
- Thin compatibility shim that normalizes byte-order macros for both kernel and non-kernel builds.
- In kernel mode it includes `<asm/byteorder.h>`, maps `__BIG_ENDIAN`/`__LITTLE_ENDIAN` to `__BYTE_ORDER`, and defines missing numeric constants if necessary. Outside the kernel it falls back to `<endian.h>`.
- Integration role is to give higher-level headers like `bitfield.h` and trace field macros a stable `__BYTE_ORDER` vocabulary regardless of environment.
- Risks/study notes: very small header, but it is foundational. If endianness macros are inconsistent here, every byte-order-sensitive encoder/decoder above it becomes suspect.
