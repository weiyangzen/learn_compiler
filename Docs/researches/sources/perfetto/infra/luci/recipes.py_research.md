# Research: sources/perfetto/infra/luci/recipes.py

Source group: `group-007468-3d94f3095025`
Grouped report: `Docs/researches/groups/group-007468-3d94f3095025_research.md`

## `sources/perfetto/infra/luci/recipes.py`
Purpose: LUCI bootstrap wrapper that finds `recipes.cfg`, resolves the pinned `recipe_engine`, ensures the engine checkout exists, and then `exec`s `recipe_engine/main.py` under `vpython3` in unbuffered mode. It is explicitly vendored and marked “DO NOT MODIFY”.

Important symbols/configuration:
- `EngineDep = namedtuple('url revision branch')` models the `recipe_engine` dependency from `recipes.cfg`.
- `MalformedRecipesCfg` wraps schema/lookup failures with the config path.
- `parse(repo_root, recipes_cfg_path)` validates `api_version == 2`, detects when the current repo is `recipe_engine` itself, normalizes relative branch names to `refs/heads/...`, and returns `(engine_dep, recipes_path)`.
- `parse_args(argv)` only cares about `-O/--project-override` for `recipe_engine=/path` and `--package`.
- `checkout_engine(...)` clones/fetches the engine into `<recipes_path>/.recipe_deps/recipe_engine`, verifies the pinned revision, hard-resets to it, and runs `git clean -qxf`.
- `main()` enforces presence of `git`, `cipd`, and `vpython3`, derives `repo_root`, clears `PYTHONPATH`, selects `.vpython3` vs debugger-specific specs via `RECIPE_DEBUGGER`, and forwards all args to the engine.

Dependencies/integration role:
- Python stdlib only plus external executables `git`, `cipd`, `vpython3`.
- Integrates local repo config (`infra/config/recipes.cfg`) with LUCI recipe execution and supports local overrides via `file://` or `-O recipe_engine=...`.

Risks:
- `checkout_engine()` is intentionally destructive inside `.recipe_deps/recipe_engine` because it does `git reset --hard` and `git clean -qxf`.
- Repo-root inference from `--package` assumes the config is always at `infra/config/recipes.cfg` depth.
- `recipes.cfg` parsing is strict and only supports schema version 2.
- Branch normalization is permissive; malformed non-`refs/` values are silently rewritten.

Study notes:
- The shell/Python shebang hack is there only to force `python3 -u`.
- `PYTHONPATH` is explicitly scrubbed to avoid contaminating the engine’s hermetic `vpython` environment.
- Windows diverges by spawning a child and ignoring signals instead of `exec`-replacing the current process.
