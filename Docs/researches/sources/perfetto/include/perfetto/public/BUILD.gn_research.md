# Research: sources/perfetto/include/perfetto/public/BUILD.gn

Source group: `group-007464-dfcf7f7ed705`
Grouped report: `Docs/researches/groups/group-007464-dfcf7f7ed705_research.md`

## `sources/perfetto/include/perfetto/public/BUILD.gn`
- Purpose: GN packaging for public Perfetto headers into `base`, `protozero`, and aggregate `public` source sets.
- Key symbols/config: `source_set("base")` exports `compiler.h`; `source_set("protozero")` exports `pb_utils.h`; `source_set("public")` aggregates C API/front-end headers and depends on `:base`, `:protozero`, `./abi:public`, `./protos`.
- Dependencies/integration: this is the top-level public include surface composition.
- Risks/study notes: dependency layering shows public headers rely on ABI and generated proto headers; consumers picking only subsets need matching deps.
