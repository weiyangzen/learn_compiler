# Research: sources/mold/third-party/zstd/.github/workflows/commit.yml

Source group: `group-007433-1a411edca47d`
Grouped report: `Docs/researches/groups/group-007433-1a411edca47d_research.md`

## `sources/mold/third-party/zstd/.github/workflows/commit.yml`
- **Purpose / configuration:** Main commit/PR CI for `dev`, split into short tests and regression testing. Exercises license checks, C standard compatibility (`c99`, `c11`, `gnu90`, etc.), multiple cross-compilers/architectures, `check`, `regressiontest`, `cxxtest`, legacy/longmatch tests, and `libzstd-nomt`.
- **Integration / risks / notes:** This is a central health gate for upstream-style maintenance and catches build regressions across ABI/toolchain variants. It depends on top-level make targets and `tests/regression/*`; caching is used for regression data. Risk: some action refs are unpinned (`actions/checkout@v4`), and container usage is declared but steps mostly run on the host.
