# Research: sources/perfetto/.github/actions/install-build-deps/action.yml

Source group: `group-007456-2716cd3f66c2`
Grouped report: `Docs/researches/groups/group-007456-2716cd3f66c2_research.md`

## `sources/perfetto/.github/actions/install-build-deps/action.yml`
- Purpose: reusable workflow fragment that restores `buildtools/`, runs `tools/install-build-deps`, and conditionally writes refreshed cache state.
- Key symbols/deps: computes `buildtools-$flags` cache key, builds an ignore list from `git ls-tree HEAD:buildtools`, compares `hashFiles('buildtools/**', 'tools/install-build-deps')` against `buildtools_hash_revision_for_cache_on_ci.txt`, then uses the cache save/restore actions.
- Integration/risk/study: this is the key build bootstrap path for Perfetto CI; it avoids caching git-tracked `buildtools/` files, and only updates cache on `main`, reducing churn but making cache freshness depend on the hash-file protocol.
