# Research: sources/perfetto/infra/config/recipes.cfg

Source group: `group-007467-fd3bb2573b28`
Grouped report: `Docs/researches/groups/group-007467-fd3bb2573b28_research.md`

## `sources/perfetto/infra/config/recipes.cfg`
Purpose: LUCI recipes package manifest.

- Declares `api_version: 2`, project/repo identifiers, and recipe roots.
- Pins external dependencies `depot_tools` and `recipe_engine` to exact revisions on `refs/heads/main`.
- Integration role: input for `recipes.py --package ...` and LUCI recipe generation/testing.
- Study note: dependency versions are explicitly pinned here rather than floating.
