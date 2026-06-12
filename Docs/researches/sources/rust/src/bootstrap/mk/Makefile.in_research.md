# Research: sources/rust/src/bootstrap/mk/Makefile.in

## Purpose
This template Makefile provides a compatibility layer over `x.py`/`bootstrap.py` for users who run `make` targets.

## Important APIs/Data Structures
Variables include `Q` for quiet/verbose command echoing, `BOOTSTRAP_ARGS`, and `BOOTSTRAP = $(CFG_PYTHON) $(CFG_SRC_DIR)src/bootstrap/bootstrap.py`. Targets include `all`, `help`, `clean`, `rustc-stage1`, `rustc-stage2`, `doc`, `check`, `check-aux`, `dist`, `distcheck`, `install`, `tidy`, `prepare`, and CI split targets for MSVC and MinGW.

## Control Flow
Make passes selected targets through to bootstrap commands. `VERBOSE` and `MAKEFLAGS -j` adjust bootstrap arguments. `check-aux` runs additional cargo/build-std/Miri test sets with specific `MIRIFLAGS` and target selections.

## Dependencies
The template depends on substitution of `CFG_PYTHON` and `CFG_SRC_DIR` by `configure.py`, GNU Make behavior, and the Python bootstrap script.

## Integration Points
`configure.py` writes a concrete `Makefile` from this template. The targets map traditional make workflows to Rust bootstrap subcommands and CI partitioning.

## Risks
Make targets are a thin veneer and can drift from `x.py` capabilities. CI split skip lists must remain balanced and accurate. Miri commands in `check-aux` are expensive and rely on environment support.

## Test/Build Signals
Signals include successful generated `Makefile` use, correct propagation of `-j`, and target-specific CI jobs such as `ci-msvc`, `ci-mingw`, `distcheck`, and `tidy`.
