# Research: sources/mold/third-party/zstd/tests/regression/config.c

Source group: `group-007454-8c1589769135`
Grouped report: `Docs/researches/groups/group-007454-8c1589769135_research.md`

## `sources/mold/third-party/zstd/tests/regression/config.c`
Purpose: builds the regression test matrix of `config_t` instances, then exposes helpers that interpret those configs for zstd APIs.

- The file is mostly macro-driven data generation. `FAST_LEVEL(x)`, `LEVEL(x)`, and `ROW_LEVEL(x, y)` expand into `param_value_t[]` tables plus named `config_t` variants; `levels.h` is included twice with different macro definitions to generate both objects and the `g_configs[]` registry.
- Important config flags are `use_dictionary`, `no_pledged_src_size`, and `advanced_api_only`. Parameter payloads use `ZSTD_cParameter` enums such as `ZSTD_c_compressionLevel`, `ZSTD_c_useRowMatchFinder`, `ZSTD_c_forceAttachDict`, `ZSTD_c_nbWorkers`, and `ZSTD_c_literalCompressionMode`.
- `config_get_level()` extracts the explicit compression level or returns `CONFIG_NO_LEVEL`. `config_get_zstd_params()` seeds from `ZSTD_getParams()` and only patches the subset representable in `ZSTD_parameters` fields.
- Integration role: this is the canonical source of test permutations consumed by `test.c` and enforced by `method.c`.
- Risks: `config_get_zstd_params()` ignores many advanced parameters present in configs (`nbWorkers`, row match finder, literal mode, long-distance matching, dict attach/search flags), so callers relying on returned `ZSTD_parameters` alone do not fully reproduce the config. Also `advanced_one_pass_small_out` is meant to exercise reduced output capacity, but `method.c` does not currently wire that helper.
- Study notes: `levels.h` is deliberately treated like an X-macro manifest. The generated configs distinguish CLI-capable paths from advanced-API-only coverage.
