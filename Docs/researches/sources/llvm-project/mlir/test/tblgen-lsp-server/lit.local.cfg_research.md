# Research: sources/llvm-project/mlir/test/tblgen-lsp-server/lit.local.cfg

## Purpose
This lit local configuration prevents the `include` helper directory from being treated as a directory of standalone tests.

## Important APIs/data structures
- `config.excludes` is assigned `["include"]`, using lit's per-directory configuration API.

## Control flow
When lit discovers tests under `mlir/test/tblgen-lsp-server`, it reads this config and skips the `include` subdirectory during test collection.

## Dependencies
It depends on LLVM lit's `config` object. It has no project code dependencies.

## Integration points
The file supports tblgen LSP tests that keep include fixtures under `include/` while avoiding accidental execution of those fixtures as tests.

## Risks
If the include fixture directory name changes, this exclusion must change with it. Removing the exclusion could make helper `.td` files appear as malformed standalone tests.

## Test/build signals
The signal is lit discovery behavior: files under `include` should not be listed or run as tests.
