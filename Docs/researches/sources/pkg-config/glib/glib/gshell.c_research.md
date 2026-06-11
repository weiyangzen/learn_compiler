# Research: sources/pkg-config/glib/glib/gshell.c

Source group: `group-007621-48a89cf4373d`
Grouped report: `Docs/researches/groups/group-007621-48a89cf4373d_research.md`

## `sources/pkg-config/glib/glib/gshell.c`
- Purpose: implements shell-like quoting, unquoting, and argv parsing for a restricted `/bin/sh`-style syntax subset.
- Important symbols: `g_shell_error_quark`, `GShellError` domain use, `g_shell_quote`, `g_shell_unquote`, `g_shell_parse_argv`, plus internal `unquote_string_inplace()` and `tokenize_command_line()`.
- Parsing model: tokenization handles blanks, newlines, comments beginning with `#` at token start, single quotes, double quotes, and backslash escapes. It explicitly does not implement shell expansions such as variables, globs, tilde expansion, redirections, or operators.
- Quote semantics: single quotes are literal-only; double quotes allow backslash escaping of `"`, `\`, `` ` ``, `$`, and newline. Outside quotes, backslash escapes the following character and removes escaped newlines.
- Dependencies: `GSList` is used as a temporary token list; `GString` builds transformed strings; `glibintl.h` provides translated error messages.
- Integration role: this is a utility layer used by higher-level process spawning code such as `g_spawn_command_line_*()` in `gspawn-win32.c`, converting a single command line into `argv`.
- Risks: behavior intentionally diverges from a real shell for unsupported features, so callers must not expect shell expansion. Comment detection is position-sensitive and fairly literal. The tokenizer/unquoter split is subtle: tokenization preserves quotes for later removal.
- Study notes: read `tokenize_command_line()` together with the long UNIX98 commentary block; that block explains the intended compliance boundary better than the function signatures alone.
