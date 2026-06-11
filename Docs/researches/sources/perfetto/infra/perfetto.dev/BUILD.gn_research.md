# Research: sources/perfetto/infra/perfetto.dev/BUILD.gn

Source group: `group-007469-b20951e234fa`
Grouped report: `Docs/researches/groups/group-007469-b20951e234fa_research.md`

## `sources/perfetto/infra/perfetto.dev/BUILD.gn`
Purpose: GN build graph for generating the static `perfetto.dev` site, including markdown docs, API/proto references, SQL reference pages, SCSS assets, and copied frontend dependencies.

Important symbols/configuration: guarded by `assert(enable_perfetto_site)`; `nodejs_bin` points to hermetic `../../tools/node`; `perfetto_website_out_dir = "$root_out_dir/site"`; `site` group aggregates all outputs; reusable templates `nodejs_script`, `md_to_html`, and `proto_reference` define most generation rules; `node_modules` installs dependencies with `pnpm install --shamefully-hoist --frozen-lockfile`; generated docs include TOC, index, SQL stats/tables, stdlib docs, trace proto references, and rendered copies of markdown docs.

Dependencies: GN, Node/pnpm/npm hermetic tool wrappers, Sass, Highlight.js, Mermaid, markdown rendering JS scripts, Python doc generators, proto files, trace-processor headers/tables, and globbing helper `../../gn/standalone/glob.py`.

Integration role: this is the build-time source of the static assets later served by the App Engine frontend in `infra/perfetto.dev/appengine/main.py`.

Risks: multiple comments note generation-time globbing, so adding/removing markdown, table headers, or assets requires rerunning `gn gen`; dependency installation is locked to `pnpm-lock.yaml`; target names derived from filenames can be fragile if path conventions change.

Study notes: read `site`, then `md_to_html`, then the glob-driven sections. The `removed_renamed_moved_files` block is notable because it preserves old docs URLs by generating placeholder pages that rely on client-side redirect logic elsewhere.
