# Research: sources/systemtap/runtime/transport/symbols.c

Source group: `group-007660-49217c3f4245`
Grouped report: `Docs/researches/groups/group-007660-49217c3f4245_research.md`

## `sources/systemtap/runtime/transport/symbols.c`
- Purpose: runtime handling for relocation messages, module section address tracking, self-module metadata, and panic-time relay dumping.
- Important symbols: `_stp_do_relocation()` accepts both current and pre-1.4 relocation message sizes for protocol compatibility; `_stp_set_stext()` updates kernel load bias and trampoline state; `get_module_sect_attrs()` synthesizes section addresses from `/sys/module/.../sections/*`; `_stp_module_notifier()` updates symbol/module address maps on module load/unload; `_stp_module_update_self()` fills `_stp_module_self` for unwinding/line data; `_stp_module_panic_notifier()` dumps relay contents on panic.
- Dependencies/config: depends on relay compatibility, symbol map helpers from `sym.h`, kallsyms export availability, sysfs file reading, and module layout compatibility macros.
- Integration role: complements transport startup by feeding relocation/module address data needed for probes, unwinding, and build-id checks.
- Risks/study notes: notifier behavior changes substantially by kernel version; sysfs section enumeration is heuristic and limited to a hardcoded section list; panic dumping walks raw relay buffers and assumes newline-delimited text.
