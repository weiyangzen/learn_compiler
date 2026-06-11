# Research: sources/llvm-project/llvm/utils/release/build-docs.sh

Source group: `group-007294-f01713591cf4`
Grouped report: `Docs/researches/groups/group-007294-f01713591cf4_research.md`

## `sources/llvm-project/llvm/utils/release/build-docs.sh`
- Purpose: release-manager shell script to configure, build, and package LLVM release documentation, including Sphinx HTML and Doxygen archives.
- Key symbols/config: `builddir=docs-build`; `-release` downloads a `llvm-project` tarball and builds from it, while `-srcdir` targets an existing checkout; `sphinx_targets` and `doxygen_targets` drive `ninja`; `package_doxygen()` renames generated HTML trees and compresses them as `.tar.xz`.
- Dependencies / risks / study notes: depends on `curl`, `cmake`, `ninja`, Sphinx, Doxygen, and release docs dependencies; paths are largely unquoted; `-no-sphinx` does not fully disable Sphinx because runtimes docs are still configured and built unconditionally; `doxygen_targets` references `$docs_target`, which is undefined in the visible script.
