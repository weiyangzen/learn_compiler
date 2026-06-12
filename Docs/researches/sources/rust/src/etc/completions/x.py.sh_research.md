# Research: sources/rust/src/etc/completions/x.py.sh

## Purpose

`sources/rust/src/etc/completions/x.py.sh` provides Bash programmable completion for the Rust repository's `x.py` bootstrap command. It maps partially typed command lines to valid top-level `x.py` commands, aliases, nested `perf` subcommands, shared bootstrap options, and command-specific switches, then fills Bash's `COMPREPLY` array with candidate completions.

The file appears to be generated or mechanically emitted: command branches are expanded inline, aliases such as `b`/`build`, `c`/`check`, `d`/`doc`, `r`/`run`, and `t`/`test` produce duplicate case arms, and common option handlers are repeated in most command branches instead of factored into helpers.

## Important APIs and Data Structures

- `_x.py()`: the completion function registered for the `x.py` command. Bash calls it with completion state available through global completion variables.
- `COMP_WORDS`: Bash array containing the tokenized command line. The function scans it to determine which `x.py` subcommand context applies.
- `COMP_CWORD`: index into `COMP_WORDS` for the word currently being completed.
- `COMPREPLY`: Bash array populated by the function with completion candidates.
- `cur` and `prev`: local variables for the current and previous command-line words.
- `cmd`: local state variable representing the inferred command context, such as `x.py`, `x.py__build`, `x.py__perf`, or `x.py__perf__benchmark`.
- `opts`: local string containing the candidate words for the active command context.
- `compgen -W`: generates completions from an explicit word list, used for options, commands, subcommands, and enumerated values such as `--warnings` and `--color`.
- `compgen -f`: generates filesystem path completions for options that take paths or arbitrary path-like values.
- `compopt`: tunes Bash completion behavior for filenames, directories, no-space completions, and no-sort registration when the user's Bash version supports it.
- `BASH_VERSINFO`: used to guard `compopt` features and to decide whether registration includes `-o nosort`.

## Control Flow

The function initializes local state, clears `COMPREPLY`, captures `cur`/`prev`, and starts with an empty `cmd`. It then loops over every token in `COMP_WORDS` and uses a `case "${cmd},${i}"` state machine to identify the active command context. The first token matching `$1` switches the state to `x.py`; recognized top-level commands and aliases then switch to branch names such as `x.py__build`, `x.py__check`, `x.py__doc`, `x.py__run`, or `x.py__test`. Under `x.py__perf`, recognized nested subcommands switch to `x.py__perf__benchmark`, `x.py__perf__cachegrind`, `x.py__perf__compare`, `x.py__perf__eprintln`, or `x.py__perf__samply`.

After command detection, a large `case "${cmd}"` selects the completion branch. Each branch assigns an `opts` string. If the current word begins with `-`, or if completion is occurring at the command/subcommand position, the branch returns candidates directly from `opts`. Otherwise, it checks `prev` to decide whether the preceding option expects a special value.

Most branches share common bootstrap option handling:

- `--config`, `--rust-profile-generate`, `--rust-profile-use`, and `--llvm-profile-use` complete filesystem paths while temporarily setting `IFS` to newline and enabling filename completion semantics on Bash 4+.
- `--build-dir` and `--src` request directory-style completion by returning an empty `COMPREPLY` with `compopt -o plusdirs` on Bash 4+.
- `--build`, `--host`, `--target`, `--rustc-error-format`, `--stage`, `--keep-stage`, `--keep-stage-std`, `--jobs`, `-j`, and `--set` return the current token and request `nospace`, letting users continue typing free-form scalar values without Bash inserting a trailing space.
- `--exclude`, `--skip`, `--on-fail`, and `--reproducible-artifact` use file completion.
- `--warnings` completes `deny`, `warn`, and `default`.
- `--color` completes `always`, `never`, and `auto`.
- `--ci` completes `true` and `false`.

Command-specific additions are encoded in the per-branch `opts` strings and selected `prev` handlers. Examples include `--test-args` for `bench` and `miri`, `--timings` for `build`/`check`, `--all-targets` for `check`, `--all` for `clean`/`fmt`, `--fix` and Clippy lint-level short flags for `clippy`, `--open`/`--json` for `doc`, Miri and test controls such as `--no-fail-fast`, `--doc`, `--tests`, and `--no-doc`, `run --args`, test-only controls like `--compiletest-rustc-args`, `--extra-checks`, `--compare-mode`, `--pass`, `--run`, `--verbose-run-make-subprocess-output`, and `--test-codegen-backend`, and `vendor --sync`.

At the end of the file, `_x.py` is registered with Bash's `complete` builtin. Bash 4.4+ receives `-o nosort -o bashdefault -o default`; older supported Bash versions omit `nosort`.

## Dependencies

The script depends on Bash programmable completion support rather than project-local runtime code. Required shell features include arrays, `case`, local variables, `compgen`, `complete`, and the Bash completion globals `COMP_WORDS`, `COMP_CWORD`, and `COMPREPLY`. Optional behavior depends on `compopt`, guarded by `BASH_VERSINFO[0] >= 4` for per-completion options and Bash 4.4+ for `complete -o nosort`.

Its domain dependency is the `x.py` CLI contract: the listed commands, aliases, nested `perf` commands, options, and accepted enum values must match the Rust bootstrap command line. Because the completion data is hard-coded, it can drift from the Python/Rust bootstrap parser unless regenerated or updated whenever `x.py` arguments change.

## Integration Points

The direct integration point is the user's interactive Bash shell. Once sourced, the final `complete -F _x.py ... x.py` registration attaches the function to invocations of `x.py`.

The script integrates conceptually with `sources/rust/x.py` and the bootstrap command surface, but it does not import or execute project code. It provides developer ergonomics for frequent workflows such as `x.py build`, `x.py test`, `x.py doc`, `x.py run`, `x.py vendor`, and `x.py perf ...`. `perf` receives a second-level command tree, so completions can distinguish `x.py perf benchmark` from `x.py perf compare` and offer different positional/option candidates.

The file also integrates with filesystem navigation through `compgen -f` and directory fallback options. Path-like options can complete actual files, while directory-like options defer to Bash's default directory completion behavior.

## Risks

- The file is long and repetitive, so manual edits can easily update one alias branch but miss its duplicate branch. `build`/`b`, `check`/`c`, `doc`/`d`, `run`/`r`, and `test`/`t` all map to duplicated command cases.
- The state-machine scan over all `COMP_WORDS` is simple and does not deeply model option arity. A later token that looks like a command can influence `cmd` even if it appears as an argument value in some contexts.
- The `opts` strings include pseudo-placeholders such as `[PATHS]...`, `[ARGS]...`, `<BASE>`, and `<MODIFIED>`. These can be offered as literal completion candidates because they are part of the `compgen -W` word list.
- Many scalar-valued options return `COMPREPLY=("${cur}")` with `nospace`, which avoids bogus guesses but provides no validation or candidate list for triples, stages, error formats, or arbitrary settings.
- Filesystem completions using unquoted command substitution, for example `COMPREPLY=($(compgen -f "${cur}"))`, can still be sensitive to whitespace in paths. Some branches mitigate this by temporarily setting `IFS` to newline, but other file-completion branches do not.
- Bash-version conditionals reduce compatibility risk, but behavior differs between older and newer Bash versions because `compopt` and `nosort` support are conditional.
- Since the script is likely generated, direct source edits may be overwritten by the generator. The authoritative source may be the completion-generation pipeline rather than this shell file.

## Test/Build Signals

No project build is required to use this file; the meaningful signal is whether Bash can source it and register `_x.py` without syntax errors. A focused syntax check can be run with:

```bash
bash -n sources/rust/src/etc/completions/x.py.sh
```

Interactive behavior can be smoke-tested in Bash by sourcing the file, setting `COMP_WORDS`/`COMP_CWORD`, invoking `_x.py x.py`, and inspecting `COMPREPLY`, or by using actual tab completion after sourcing it in an interactive shell. Useful cases include top-level command completion, alias completion, `x.py perf` nested subcommands, enum completions for `--warnings`, `--color`, and `--ci`, and file/directory behavior for `--config`, `--build-dir`, and `--src`.

This research pass did not modify the source file or run a full Rust build. The source was inspected statically; the file length is 5,273 lines, which supports the observation that behavior is mostly generated/repeated branch logic.
