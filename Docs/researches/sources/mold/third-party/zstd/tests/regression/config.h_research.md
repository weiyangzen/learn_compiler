# Research: sources/mold/third-party/zstd/tests/regression/config.h

Source group: `group-007454-8c1589769135`
Grouped report: `Docs/researches/groups/group-007454-8c1589769135_research.md`

## `sources/mold/third-party/zstd/tests/regression/config.h`
Purpose: declares the regression configuration model shared between the runner and compression method implementations.

- Core types are `param_value_t`, `param_values_t`, and `config_t`. `config_t` combines human-readable naming, optional CLI arguments, advanced API parameter lists, and behavioral switches.
- `ZSTD_STATIC_LINKING_ONLY` is defined before including `<zstd.h>`, which permits use of internal/static-linking-only enums and structs like `ZSTD_parameters`.
- Exposes `config_skip_data()`, `config_get_level()`, `config_get_zstd_params()`, and the NULL-terminated global `configs`.
- Integration role: this header is the contract between configuration enumeration and method execution.
- Risks: `CONFIG_NO_LEVEL` is encoded as `(-ZSTD_TARGETLENGTH_MAX - 1)`, so code must treat it as a sentinel and not a real parameter value.
- Study notes: comments clarify the intended split between CLI-derived settings and advanced API parameterization.
