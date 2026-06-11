# Research: sources/llvm-project/llvm/test/Bindings/OCaml/lit.local.cfg

Source group: `group-006705-82aea94b77ae`
Grouped report: `Docs/researches/groups/group-006705-82aea94b77ae_research.md`

## `sources/llvm-project/llvm/test/Bindings/OCaml/lit.local.cfg`
- Purpose: enables `.ml` tests and skips them if OCaml bindings are unavailable.
- Key symbols/config: `config.suffixes = [".ml"]` and `if not "ocaml" in config.root.llvm_bindings`.
- Dependencies/integration: lit plus OCaml bindings configuration from the root test setup.
- Risks/study notes: availability is feature-driven, so missing bindings manifest as skips rather than failures.
