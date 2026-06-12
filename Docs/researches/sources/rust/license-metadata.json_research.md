# Research: sources/rust/license-metadata.json

## Purpose
This JSON file records license metadata for selected files, directories, and grouped assets in the Rust source tree. It supplements the repository's main licensing model for imported or specially licensed components.

## Important APIs/Data Structures
The root object has a `files` tree with nested `children`. Nodes use `type` values such as `root`, `directory`, `file`, and `group`. License records contain `spdx` expressions and `copyright` arrays. Group nodes can list `directories` and `files` sharing a license.

## Control Flow
There is no executable control flow. Consumers traverse the tree from `files`, inheriting or overriding license metadata by node as appropriate for reporting or auditing.

## Dependencies
The file depends on JSON syntax and SPDX expression conventions. It references repository-relative paths such as `src/gcc`, `src/llvm-project`, `library/backtrace`, rustdoc static assets, Unicode data, and documentation subtrees.

## Integration Points
License checking, distribution packaging, and source audit tooling can consume this file to identify non-default licenses. It connects repository paths to license obligations that may matter for source tarballs and binary distributions.

## Risks
Path drift and license drift are the main risks. If files move, new third-party assets are added, or upstream licenses change without updating this metadata, audit results become stale. Complex SPDX expressions require consumers to parse conjunctions and exceptions correctly.

## Test/Build Signals
Signals are likely from tidy/license audit jobs and distribution packaging checks rather than compilation. JSON validity, path existence, and SPDX expression validation are the most relevant automated checks.
