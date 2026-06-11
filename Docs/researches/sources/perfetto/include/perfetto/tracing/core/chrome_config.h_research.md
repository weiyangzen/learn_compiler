# Research: sources/perfetto/include/perfetto/tracing/core/chrome_config.h

Source group: `group-007465-f0e78582ac54`
Grouped report: `Docs/researches/groups/group-007465-f0e78582ac54_research.md`

## `sources/perfetto/include/perfetto/tracing/core/chrome_config.h`
Thin aliasing wrapper that includes `forward_decls.h` and the generated `chrome_config.gen.h`. Its purpose is to expose `perfetto::ChromeConfig` via namespace aliasing while isolating generated-header inclusion to implementation sites. Dependency is the generated config proto header. Risk is negligible; this is mostly namespace/build-structure glue.
