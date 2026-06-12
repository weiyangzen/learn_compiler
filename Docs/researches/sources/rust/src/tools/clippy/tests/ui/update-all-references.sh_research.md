# Research: sources/rust/src/tools/clippy/tests/ui/update-all-references.sh

## Purpose
Shell convenience wrapper for refreshing every Clippy UI reference artifact from the current test outputs. The file is 3 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Shell APIs: `dirname`, `cd`, command substitution, globs, and a delegated `./update-references.sh` invocation.
- Data handled by the script is the set of UI reference files matching `*.stderr`, `*.fixed`, and `*.stdout`.

## Control flow
The script has linear shell control flow: it resolves its own directory, changes to the repository-relative `tests/ui` directory, and invokes `./update-references.sh` over every `*.stderr`, `*.fixed`, and `*.stdout` artifact.

## Dependencies
The script depends on Bash and on the sibling `update-references.sh` tool in the Clippy UI test directory.

## Integration points
- Integrates with Clippy's UI-test maintenance workflow by forwarding all local reference artifacts to `update-references.sh`.
- Its path-relative `cd` makes it intended to be run from any current working directory.

## Risks
- The main risk is overfitting the lint to these examples while missing nearby syntactic variants.

## Test/build signals
- No `//~` expected-diagnostic annotations appear in this file; the signal is successful compilation or harness-side behavior.
- Build signal is shell execution of `update-references.sh` against all UI reference suffixes.
