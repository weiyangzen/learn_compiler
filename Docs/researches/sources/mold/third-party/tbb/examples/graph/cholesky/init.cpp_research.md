# Research: sources/mold/third-party/tbb/examples/graph/cholesky/init.cpp

Source group: `group-007395-e48c99c5ec81`
Grouped report: `Docs/researches/groups/group-007395-e48c99c5ec81_research.md`

## `sources/mold/third-party/tbb/examples/graph/cholesky/init.cpp`
- Purpose: provide matrix input/output utilities for the Cholesky example, either reading a symmetric matrix from disk or generating a deterministic positive-definite one.
- Important symbols: `posdef_gen` builds a lower-triangular `L`, transposes it to `LT`, then computes `A = L * LT` with `cblas_dgemm`; `matrix_init` reads `n` and lower-triangular entries or allocates/generated data; `matrix_write` writes either full or triangular-friendly output.
- Dependencies/integration: uses CBLAS (`mkl_cblas.h`) and is the implementation backing the forward declarations in `cholesky.cpp`.
- Risks/study notes: file-read and file-write failures terminate with `std::exit`; input format is assumed to contain only lower-triangular values and is mirrored to keep symmetry; output format for `is_triangular=true` writes two matrix views separated by a blank line, which matters for any downstream parser.
