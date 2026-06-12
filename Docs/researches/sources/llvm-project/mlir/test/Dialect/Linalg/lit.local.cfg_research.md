# Research: sources/llvm-project/mlir/test/Dialect/Linalg/lit.local.cfg

Purpose
This lit config excludes Linalg TableGen input data from being treated as tests.

Important APIs/data structures
It assigns `config.excludes = ["td"]`.

Control flow
There is no dynamic control flow; the directory named `td` is always excluded.

Dependencies
It depends only on lit's `config` object.

Integration points
The exclusion lets actual Linalg tests coexist with reusable `.td` input sequences.

Risks
If the directory layout changes, this static exclusion may either miss inputs or hide real tests.

Test/build signals
Lit discovery should skip the `td` directory under `Dialect/Linalg`.
