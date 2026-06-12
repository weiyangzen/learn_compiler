# Research: sources/llvm-project/mlir/test/mlir-pdll-lsp-server/lit.local.cfg

## Purpose
Configures the PDLL LSP server test directory to ignore include fixtures.

## Important APIs/Data Structures
Sets `config.excludes = ["include"]`.

## Control Flow
Lit inherits root settings, then excludes the local include directory from test discovery.

## Dependencies
Depends on lit's `config` object and the local directory layout.

## Integration Points
Allows `.td` include fixtures to be used by LSP tests without being run as tests.

## Risks
Additional helper directories need explicit exclusion if added.

## Test/Build Signals
Lit discovery should omit `mlir-pdll-lsp-server/include`.

Source length: 1 lines.
