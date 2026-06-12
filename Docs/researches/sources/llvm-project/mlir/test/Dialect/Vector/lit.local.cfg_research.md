# Research: sources/llvm-project/mlir/test/Dialect/Vector/lit.local.cfg

Purpose
This local lit config excludes Vector dialect TableGen input sequences from test discovery.

Important APIs/data structures
It uses `config.excludes` with the single entry `td`.

Control flow
The file unconditionally marks the `td` directory as excluded.

Dependencies
It depends only on the lit `config` object.

Integration points
The file protects support inputs used by RUN lines from being executed as standalone tests.

Risks
The static exclusion can become stale if helper inputs move or if a test directory is later named `td`.

Test/build signals
Lit should discover Vector dialect tests while omitting the local `td` directory.
