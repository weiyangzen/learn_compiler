# Research: sources/lttng-tools/src/common/string-utils/string-utils.cpp

Source group: `group-007336-3c12b2c48cb0`
Grouped report: `Docs/researches/groups/group-007336-3c12b2c48cb0_research.md`

## `sources/lttng-tools/src/common/string-utils/string-utils.cpp`
Implements miscellaneous string helpers: star-only glob normalization/detection, selective unescaping, delimiter-aware splitting with optional delimiter escaping, freeing/counting arrays of strings, and append helpers `strutils_append_str()` / `strutils_appendf()`.
Important behavior details: `strutils_split()` preserves empty substrings, only treats `\delim` specially when `escape_delim` is true, and uses `lttng_dynamic_pointer_array`. The star-glob helpers only understand `*`, not full glob syntax.
Integration role is utility parsing/building for CLI and config-like inputs. Risks: semantics are deliberately narrow and easy to misuse as a general parser; `strutils_appendf()` depends on `vsnprintf` sizing behavior and keeps old string unchanged only on success.
