# Research: sources/lttng-tools/extras/pre-commit.py

Source group: `group-007310-efafde595b0d`
Grouped report: `Docs/researches/groups/group-007310-efafde595b0d_research.md`

## `sources/lttng-tools/extras/pre-commit.py`
Repository hook runner implementing staged-file checks for C comment style, `clang-format`, optional `clang-tidy`, `black`, and SPDX tags. Important functions are `clang_format()`, `clang_tidy()`, `cpp_comment_style()` using `clang.cindex`, `python_blacken()`, and `spdx_tags()` with `is_text_file()`; file lists come from `git diff --cached --diff-filter=d`. Integration role is contributor-side quality enforcement; risks include toolchain version pinning (`clang-format` major 16), dependence on `libclang` Python bindings, simplistic MIME/text detection, and hook-only checks that CI must mirror to avoid drift.
