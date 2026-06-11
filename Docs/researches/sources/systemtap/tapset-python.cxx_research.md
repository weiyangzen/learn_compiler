# Research: sources/systemtap/tapset-python.cxx

Source group: `group-007666-d3813a0641ab`
Grouped report: `Docs/researches/groups/group-007666-d3813a0641ab_research.md`

## `sources/systemtap/tapset-python.cxx`
- Purpose: implements Python 2/3 probes by resolving module/function patterns externally, publishing probe metadata through procfs, and attaching to HelperSDT markers in the target interpreter.
- Important symbols/config:
  - Tokens: `python2`/`python3`, `module`, `function`, optional `call` or `return`.
  - `python_builder::resolve()` shells out to `stap-resolve-module-function.py` under the appropriate Python interpreter to expand module/function patterns.
  - `python_derived_probe_group` aggregates resolved probes into embedded C strings `python2_probe_info` / `python3_probe_info`, each line encoding `module|function|flags|index`.
  - `python_var_expanding_visitor` rewrites Python pseudo-variables into helper calls like `python3_get_var_obj`, `Py3Object_Repr`, or local-dump helpers for `$$parms/$$locals/$$vars`.
- Dependencies:
  - Procfs tapset support for `_stp_python2_probes` / `_stp_python3_probes`.
  - HelperSDT Python extension modules and marker providers; Python 3 also installs an `Init` mark probe calling `python3_initialize($arg2)`.
  - External script and interpreter binaries (`PYTHON_BASENAME`, `PYTHON3_BASENAME`).
- Integration role:
  - One high-level Python probe can expand into multiple concrete probes after resolver expansion.
  - Actual runtime instrumentation is via `process(...).library(...).provider("HelperSDT*").mark(...)` synthetic probes.
  - The procfs metadata file is the control plane the HelperSDT module reads to know what breakpoints to activate.
- Risks:
  - Strong dependence on external helper scripts/modules and exact marker ABI.
  - Variable expansion order matters; the builder explicitly expands Python vars before any later handling of synthetic `$$$arg3`.
  - Probe keys are only per-session unique when combined with `module_name()`.
- Study notes:
  - This tapset is a layered system: resolver script -> procfs metadata -> HelperSDT -> SDT marker probes -> variable helper calls.
  - The `python_derived_probe` objects themselves are mostly metadata carriers for the procfs payload.
