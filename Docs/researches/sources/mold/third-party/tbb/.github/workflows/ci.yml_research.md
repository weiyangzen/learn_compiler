# Research: sources/mold/third-party/tbb/.github/workflows/ci.yml

Source group: `group-007393-4caf029903d1`
Grouped report: `Docs/researches/groups/group-007393-4caf029903d1_research.md`

## `sources/mold/third-party/tbb/.github/workflows/ci.yml`
Purpose: main oneTBB GitHub Actions pipeline covering docs, codespell, copyright checks, Python module builds, cross-platform test matrices, and examples.

Important symbols/configuration: jobs span Linux/macOS/Windows with multiple compiler/C++ standard/build-type combinations; environment variables tune concurrency and `ctest` timeout; `pages` publishes docs on pushes to `master`; `copyright_check` edits diffed files to validate year ranges.

Dependencies/integration: drives the repository’s CI/release verification through CMake, `ctest`, Sphinx, apt/pip installs, and GitHub artifact/pages actions.

Risks/study notes: large matrix means CI behavior is a major integration contract; the `pages` job force-pushes `gh-pages` and amends commits, so it is operationally sensitive; this workflow is infrastructure-only but crucial for proving portability and packaging.
