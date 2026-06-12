# Research: sources/llvm-project/mlir/utils/emacs/tblgen-lsp-client.el

## Purpose
`tblgen-lsp-client.el` registers LLVM TableGen language-server support for Emacs `lsp-mode`.

## Important APIs and Data Structures
`lsp-register-client`, `make-lsp-client`, `lsp-stdio-connection`, customization group `lsp-tblgen`, variables `lsp-tblgen-server-executable` and `lsp-tblgen-server-args`, and setup function `lsp-tblgen-setup`.

## Control Flow
The file requires `lsp-mode`, defines configurable server executable and argument variables, and registers an LSP client that starts the TableGen language server for TableGen buffers.

## Dependencies
Depends on Emacs Lisp, `lsp-mode`, and a `tblgen-lsp-server` executable available on PATH or through customization.

## Integration Points
This supports Emacs editing of `.td` files used by MLIR and LLVM TableGen.

## Risks
Server argument defaults and mode matching must track the language server and user's TableGen major mode. `lsp-mode` API changes may require updates.

## Test and Build Signals
Loading the file and starting LSP in a TableGen buffer without errors validates the integration.
