# Research: sources/llvm-project/mlir/utils/emacs/mlir-lsp-client.el

## Purpose
`mlir-lsp-client.el` registers MLIR language-server support for Emacs `lsp-mode`.

## Important APIs and Data Structures
`lsp-register-client`, `make-lsp-client`, `lsp-stdio-connection`, customization group `lsp-mlir`, variable `lsp-mlir-server-executable`, and setup function `lsp-mlir-setup`.

## Control Flow
When loaded, the file requires `lsp-mode`, defines a custom executable path defaulting to `mlir-lsp-server`, and exposes setup code that registers an LSP client for MLIR buffers using stdio transport.

## Dependencies
Depends on Emacs Lisp, `lsp-mode`, and an installed `mlir-lsp-server` executable.

## Integration Points
This is editor tooling integration for MLIR source files in Emacs.

## Risks
Executable lookup and major-mode association must match user installations. API changes in `lsp-mode` can break client registration.

## Test and Build Signals
Loading the file without Emacs Lisp errors and successfully starting `mlir-lsp-server` from an MLIR buffer are the primary signals.
