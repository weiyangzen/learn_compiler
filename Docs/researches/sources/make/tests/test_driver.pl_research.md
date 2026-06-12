# Research: sources/make/tests/test_driver.pl

## Purpose
Generic Perl test harness used by the GNU Make tests. It owns command-line parsing, environment sanitization, platform detection, test discovery, per-test working directories, command execution with timeout, output comparison, failure artifact creation, and cleanup.

## Important APIs/Data Structures
Major APIs include `toplevel`, `parse_command_line`, `run_all_tests`, `which`, `resetENV`, `cmd2str`, `compare_answer`, `compare_output`, `run_command`, `run_command_with_output`, `remove_directory_tree`, `touch`, `utouch`, `create_file`, `create_dir_tree`, `compare_dir_tree`, and filename helpers such as `get_tmpfile`, `get_logfile`, `get_basefile`, `get_difffile`, and `get_runfile`. State tracks category/test counts, failure artifacts, environment snapshots, port type, paths, timeout, debug/detail/keep flags, and temporary naming counters.

## Control Flow
The top-level flow captures a safe environment, determines OS/port conventions, locates source/work/temp/script paths, calls suite hooks, parses options, recreates temporary/work directories, discovers test scripts, runs each test in an isolated directory via Perl `do`, restores stdin and cwd, compares outputs, records failures, and removes passing work directories unless `-keep` is set. Command execution redirects stdout/stderr to log files, uses platform-specific timeout handling, resets the environment after each command, and normalizes output differences for Windows, VMS, z/OS, path separators, and regex expectations.

## Dependencies
Depends on Perl core modules `Config`, `Cwd`, `File::Spec`, and `File::Temp`, optional system `diff`, platform shell semantics, and suite-provided hooks (`set_defaults`, `set_more_defaults`, `valid_option`, `setup_for_test`, `print_usage`, `print_help`).

## Integration Points
Provides the common harness layer consumed by `run_make_tests.pl` and individual test scripts. Its failure artifact naming and comparison behavior define how Make test results are reported to developers and CI.

## Risks
Risks include extensive global state, platform-specific comparison relaxations hiding real failures, recursive directory deletion bugs, timeout signal behavior differing by OS, environment reset omissions, and string-form commands reintroducing shell quoting issues. The harness assumes tests are well-behaved Perl files that return `1` or `-1` for skip.

## Test/Build Signals
Signals include total/category pass counts, generated `.log`, `.base`, `.diff`, and `.run` files on failure, timeout messages in logs, clean environment variables during recipes, and correct cleanup behavior under `-keep` and passing/failing tests.
