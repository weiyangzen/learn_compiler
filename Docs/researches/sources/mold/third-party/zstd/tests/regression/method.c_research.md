# Research: sources/mold/third-party/zstd/tests/regression/method.c

Source group: `group-007454-8c1589769135`
Grouped report: `Docs/researches/groups/group-007454-8c1589769135_research.md`

## `sources/mold/third-party/zstd/tests/regression/method.c`
Purpose: implements the regression “methods” matrix: multiple compression entrypoints that all execute a given `config_t` against a given `data_t`.

- Global `g_zstdcli` is set by `method_set_zstdcli()` for shell-based CLI testing.
- `buffer_state_t` caches loaded inputs, optional dictionary, and reusable compression/decompression buffers. `buffer_state_create()` preloads directory contents and sizes the scratch buffers with `ZSTD_compressBound(max_size)`.
- Implemented methods cover simple one-shot APIs, `CCtx` APIs, advanced `CCtx` parameter setting, modern streaming (`ZSTD_compressStream2`), legacy streaming (`ZSTD_compressStream`/`ZSTD_endStream`), CDict-based streaming, and CLI invocation via `popen()`.
- `advanced_config()` is the central advanced-API setup routine; it resets the context, applies every `param_value_t`, and optionally loads the raw dictionary.
- Integration role: this is the execution engine behind `methods[]`, which `test.c` iterates across all datasets/configs.
- Risks:
  - `buffer_state_destroy()` leaks `inputs`, `dictionary`, `compressed`, and `decompressed`; it only frees the struct.
  - `advanced_one_pass_small_out` is registered with `.compress = advanced_one_pass_compress` instead of `advanced_one_pass_compress_small_output`, so the reduced-output-capacity test path is dead.
  - `compress_cctx_compress()` skips `advanced_api_only` configs and mostly uses legacy level/dict APIs; configs without explicit levels fall back to `ZSTD_compress_advanced()`, which is a different coverage path.
  - CLI command construction is fixed-size (`char cmd[1024]`) and shell-based.
- Study notes: the code distinguishes method-specific skip logic from config-level skip logic. Many pairings are intentionally skipped rather than forced through incompatible APIs.
