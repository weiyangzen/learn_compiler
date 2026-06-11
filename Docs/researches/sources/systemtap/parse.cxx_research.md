# Research: sources/systemtap/parse.cxx

Source group: `group-007654-c3f243f87417`
Grouped report: `Docs/researches/groups/group-007654-c3f243f87417_research.md`

## `sources/systemtap/parse.cxx`
- Purpose: core recursive-descent parser and lexer for SystemTap scripts, plus two preprocessing layers: macro expansion (`@define`, `@foo(...)`) and conditional preprocessing (`%(... %? ... %: ... %)`).
- Important symbols: `lexer`, `parser`, top-level `parse*()` entry points, `eval_pp_conditional()`, `parse_all()`, `parser_completion_state` plumbing, and many `parse_*` nonterminals building AST nodes such as `probe`, `functiondecl`, `vardecl`, `statement`, and expression subclasses from `staptree.h`.
- Configuration/version gates: `pf_*` flags alter privilege/error/compatibility behavior; `lexer::has_version()` and explicit checks gate keywords/operators like `private`, `@const`, `@variance`, `@kregister`, `@kderef`, and ternary associativity changes. `HAVE_LANGUAGE_SERVER_SUPPORT` adds completion-state handoff on parse errors.
- Dependencies: tightly coupled to `staptree.h`, `session.h`, `stringtable.h`, `staputil.h`; uses `fnmatch`, `strverscmp`, `strtoull/strtoll`, and Boost.Asio `thread_pool/post` for multi-file parsing.
- Integration role: this is the front end that turns script text into `stapfile`/AST objects, resolves command-line argument substitutions, records source locations/token chains for diagnostics, and populates session-scoped library macros and warnings.
- Risks: ownership is entirely manual (`new`/`delete` on tokens, macros, AST helpers), making leak/dangling behavior easy to introduce; `parse_all()` comments claim per-thread session copies, but the code actually shares one `systemtap_session` guarded only around selected mutations, so thread-safety depends on disciplined lock coverage; macro/preprocessor behavior is intentionally permissive for unknown `@words`, which can hide mistakes until later phases.
- Study notes: useful seams are `scan_pp1()` for macro expansion, `scan_pp()` for conditional inclusion, `parse_probe()/parse_functiondecl()/parse_expression()` for grammar entry points, and `parse_target_symbol_components()` for DWARF-style `$var`/`@cast` access syntax.
