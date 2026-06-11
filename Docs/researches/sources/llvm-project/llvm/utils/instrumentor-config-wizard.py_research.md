# Research: sources/llvm-project/llvm/utils/instrumentor-config-wizard.py

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/instrumentor-config-wizard.py`
Implements `InstrumentorConfigWizard`, an interactive CLI that finds `opt`, generates default instrumentor JSON config, lets users toggle opportunities/args, and optionally generates runtime stubs. Key methods are `find_opt`, `generate_default_config`, `configure_*`, `generate_runtime_stubs`, and `run_interactive`. Risk/study: `--input` is effectively overwritten because `run_interactive()` always regenerates config, terminal clearing is shell-dependent, and the config model is complex enough that navigation/state bugs are plausible.
