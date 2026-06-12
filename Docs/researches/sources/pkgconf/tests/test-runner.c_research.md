# Research: sources/pkgconf/tests/test-runner.c

## Purpose
Implements pkgconf's fixture-driven integration test harness. It parses `.test` files, builds hermetic pkgconf client state, runs internal CLI code or external tools, compares stdout/stderr/exit codes, and manages temporary setup such as directories, copies, and symlinks.

## Important APIs/Data Structures
Important structures are `pkgconf_test_case_t`, `pkgconf_test_state_t`, `pkgconf_test_environ_t`, `pkgconf_test_output_t`, `pkgconf_test_flag_pair_t`, and `pkgconf_test_keyword_pair_t`. Important functions include `load_test_case`, `run_test_case`, `process_test_directory`, `handle_substs`, `personality_for_test`, `run_setup`, `run_tool`, and `test_match_buffer`.

## Control Flow
`main` parses `--test-fixtures`, `--tool-dir`, `--debug`, and optional `--test-case`; a single file or sorted directory of `.test` files is loaded through `pkgconf_parser_parse`; keyword handlers populate a test case; setup creates temporary files when needed; the harness either invokes an external tool with `popen` or calls `pkgconf_cli_run`; outputs are trimmed and matched; failures emit annotated diagnostics and cleanup frees buffers/lists.

## Dependencies
Depends on libpkgconf buffers, parser, path lists, tuple definitions, client output callbacks, CLI core, getopt_long, platform filesystem APIs, and optional non-lite personality/debug tracing support.

## Integration Points
Meson builds this with CLI sources and libpkgconf, then uses it for the named fixture suites including parser, solver, SBOM, sysroot, tuple, spdxtool, and symlink tests.

## Risks
The test DSL is offset-based and bsearch-based, so keyword tables must remain sorted by case-insensitive name. External tool stderr is still noted as going to real stderr. Temporary directory setup and `%PWD%` substitution are platform-sensitive, and Windows disables symlink setup. `popen` command construction uses strings, so tool/argument escaping must remain controlled by trusted fixtures.

## Test/Build Signals
Signals are `PASS`, `FAIL`, and `SKIP` lines plus annotated failure blocks. `meson test <suite>` validates parser compatibility, CLI flag mapping, environment substitution, expected-output matching, and cleanup behavior.
