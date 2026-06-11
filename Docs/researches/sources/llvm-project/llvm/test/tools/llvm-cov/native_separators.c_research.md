# Research: sources/llvm-project/llvm/test/tools/llvm-cov/native_separators.c

Source group: `group-006996-22991af24aea`
Grouped report: `Docs/researches/groups/group-006996-22991af24aea_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-cov/native_separators.c`
- Purpose/role: Windows-only `llvm-cov show` regression for native path separator rendering in text and HTML outputs.
- Key content: `REQUIRES: system-windows`; exercises `llvm-profdata merge`, `llvm-cov show`, `-format=html`, `-path-equivalence`, and FileCheck macros with `%{fs-sep}`. The C body is just `int main() {}`; test value is in the RUN lines and `TEXT-INDEX` / `HTML-INDEX` / `HTML` checks.
- Risks/study notes: Depends on prebuilt `native_separators.covmapping` and on Windows path normalization behavior, including `LLVM_WINDOWS_PREFER_FORWARD_SLASH`. Good reference for path canonicalization expectations in coverage reports.
