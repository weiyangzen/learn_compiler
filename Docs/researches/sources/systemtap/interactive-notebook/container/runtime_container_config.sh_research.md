# Research: sources/systemtap/interactive-notebook/container/runtime_container_config.sh

Source group: `group-007650-3d5581bbace3`
Grouped report: `Docs/researches/groups/group-007650-3d5581bbace3_research.md`

## `sources/systemtap/interactive-notebook/container/runtime_container_config.sh`
Purpose: post-install runtime configurator for the notebook container, rewriting `isystemtap/constants.py` and LSP config to target the host SystemTap via SSH. Important behavior is discovering the installed Python package path, setting `SSH_DEST='127.0.0.1'`, deriving an absolute `stap` path from `STAP_PREFIX`, and editing `jupyter_stap_lsp.json` with `jq`. Risks/study notes: it rewrites installed package files in place, assumes `jq` and `jupyter --config` layout, and shells around quoted values somewhat loosely.
