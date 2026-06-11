# Research: sources/systemtap/hash.cxx

Source group: `group-007650-3d5581bbace3`
Grouped report: `Docs/researches/groups/group-007650-3d5581bbace3_research.md`

## `sources/systemtap/hash.cxx`
Purpose: compute stable cache keys for compiled scripts and helper artifacts (`stapconf`, tracequery, typequery, uprobes) from toolchain, runtime, kernel, and script inputs. Important symbols are `stap_hash`, `get_base_hash`, `create_hashdir`, and the exported `find_*_hash` functions; dependencies include `session.h`, `staputil.h`, `mdfour.h`, filesystem metadata (`stat`), and environment variable `SYSTEMTAP_NLEVELS`. Integration role: it drives cache path/module naming (`s.module_name`, `s.hash_path`, `s.translated_source`) and writes per-hash audit logs. Risks/study notes: hashing uses MD4-style code for cache identity, not security; `add(const unsigned char*)` logs pointer values rather than buffer contents to `parm_stream`, and cache invalidation is intentionally sensitive to compiler/runtime/kernel mtimes and custom flags.
