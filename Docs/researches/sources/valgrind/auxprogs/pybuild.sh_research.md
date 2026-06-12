# Research: sources/valgrind/auxprogs/pybuild.sh

## Purpose
`pybuild.sh` is a quality gate for generated single-file Python utilities such as Cachegrind's `cg_annotate`, `cg_diff`, and `cg_merge`. It formats, type-checks, lints, and then asks `make` to generate the final output file from an input.

## Important APIs/Data Structures
- Arguments are `auxprogs`, `infile`, and `outfile`; missing `outfile` exits with failure.
- Python target versions are `ver=3.9` and `pyver=py39`.
- Tools run are `black`, `isort`, `mypy --strict`, `pyright`, `ruff`, and `pylint`.
- `pylint` uses `$auxprogs/pylintrc`.

## Control Flow
With `set -e`, the script runs each formatter/checker in order. For Pyright it copies the input to a temporary `.py` file because Pyright refuses non-`.py` names, then removes that file. If all checks pass, it runs `make $outfile` to let the build system produce the generated script.

## Dependencies
It depends on POSIX shell, `black`, `isort`, `mypy`, `pyright`, `ruff`, `pylint`, `mktemp`, `cp`, `rm`, and `make`. It assumes each checked Python input is compatible with Python 3.9 and any `pyright: strict` comments in the file.

## Integration Points
`cachegrind/Makefile.am` exposes `pyann`, `pydiff`, and `pymerge` targets that call this script for Cachegrind Python frontends. The final generated files are distributed as simple scripts rather than Python packages.

## Risks
- The toolchain is external to Valgrind's C build and may not be installed in many developer environments.
- `black` and `isort` modify the input file in place.
- The temporary file construction depends on `mktemp --tmpdir`, which is GNU-style.
- Version mismatches across linters can produce inconsistent failures.

## Test/Build Signals
Successful output is a complete sequence of tool sections ending in `== config.status ==` and a generated `$outfile`. Cachegrind-specific signals are successful `make pyann`, `make pydiff`, and `make pymerge`.
