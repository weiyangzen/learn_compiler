# Research: sources/systemtap/staputil.h

Source group: `group-007665-f70dc04735be`
Grouped report: `Docs/researches/groups/group-007665-f70dc04735be_research.md`

## `sources/systemtap/staputil.h`
- Purpose: public utility header exposing localization macros, generic string/number helpers, process-launch APIs, path helpers, regex helpers, and small RAII utilities used throughout the codebase.
- Important symbols: translation/formatting macros `_`, `_F`, `SEMANTIC_ERROR`, `PARSE_ERROR`; process APIs `stap_spawn*`, `stap_system*`, `stap_waitpid`; path/string helpers `find_executable`, `cmdstr_join`, `escape_glob_chars`, `normalize_machine`; templated casts `lex_cast`, `lex_cast_qstring`, `hex_dump`; RAII helpers `save_and_restore` and `stap_sigmasker`; container helper `delete_map`; `Array2D` for Levenshtein.
- Dependencies/configuration: `config.h`, `privilege.h`, `stringtable.h`, optional NLS headers, POSIX signal/spawn/poll headers, and a compile-time C++11 sanity check.
- Integration role: this header is the common interface layer consumed by parser/AST code (`staptree*`), runtime-support code, and general front-end utilities. It centralizes conventions for error text, path normalization, process handling, and quoting.
- Risks: heavy macro use means many subsystems are tightly coupled to this header; inline helpers like `resolve_path()` silently fall back to the original path on `realpath()` failure, so callers must know whether canonicalization is mandatory; `lex_cast_qstring()` and other templated stringification helpers are convenient but pervasive, so behavior changes here would ripple widely.
- Study notes: read this header first to understand the project’s “utility vocabulary,” then use `staputil.cxx` for actual semantics and edge cases.
