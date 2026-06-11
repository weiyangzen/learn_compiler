# Research: sources/perfetto/tools/gn_utils.py

Source group: `group-007571-e8e01983b5e9`
Grouped report: `Docs/researches/groups/group-007571-e8e01983b5e9_research.md`

## `sources/perfetto/tools/gn_utils.py`
- Purpose: shared GN/Ninja introspection layer used to generate and analyze build descriptions, generated headers, target dependency structure, and ODR-risk conditions.
- Important symbols/config: `_tool_path()` routes through `tools/run_buildtools_binary.py`; `prepare_out_directory`, `load_build_description`, `BuildDescription`, and `create_build_descriptions` manage temporary GN outputs; `compute_source_dependencies()` parses `ninja -t deps`; `check_or_commit_generated_files()` implements “check vs overwrite” workflows.
- Core model: `GnParser.Target` normalizes GN JSON into richer target objects, including propagated `cflags/defines/include_dirs/ldflags`, proto classification (`proto`, `protozero`, `ipc`, `descriptor`, `source_set`), action metadata, linker-unit boundaries, and third-party `//gn:*` dependency cutoffs.
- Integration role: this is build-graph glue for generators/exporters targeting other build systems, especially where GN `source_set` semantics must be emulated outside GN.
- Risks/study notes: behavior is heavily convention-driven (`*_gen` naming, metadata keys, action arg shapes, `//gn` remapping); many assertions abort on unexpected GN shapes; `ODRChecker` only ignores configured targets and treats non-header-only repeated source-set reachability as fatal; correctness depends on GN JSON schema stability.
