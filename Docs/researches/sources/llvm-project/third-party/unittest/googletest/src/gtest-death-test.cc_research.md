# Research: sources/llvm-project/third-party/unittest/googletest/src/gtest-death-test.cc

## Purpose

`gtest-death-test.cc` implements GoogleTest death tests: assertions that run a statement in a child process and verify that it terminates as expected and emits matching stderr. It supports POSIX fork/exec styles, Windows process creation, Fuchsia process launching, and platform-specific status transfer.

## Important APIs/data structures

- Flags: `death_test_style`, `death_test_use_fork`, and `internal_run_death_test`.
- Public predicates: `ExitedWithCode` and, on non-Windows/non-Fuchsia systems, `KilledBySignal`.
- `internal::InDeathTestChild()` reports whether execution is currently in a death-test subprocess.
- `DeathTest`, `DeathTestImpl`, `DefaultDeathTestFactory`, `NoExecDeathTest`, `ExecDeathTest`, `WindowsDeathTest`, and `FuchsiaDeathTest` make up the implementation hierarchy.
- `DeathTestOutcome` tracks `IN_PROGRESS`, `DIED`, `LIVED`, `RETURNED`, and `THREW`.
- Status bytes `L`, `R`, `T`, and `I` communicate child outcomes to the parent over a pipe or equivalent handle.
- `InternalRunDeathTestFlag` parsing decodes file, line, index, and write-channel details from `--gtest_internal_run_death_test`.

## Control flow

Death-test creation goes through `DeathTest::Create`, which delegates to the current `DeathTestFactory`. `DefaultDeathTestFactory::Create` increments the current test's death-test count, checks whether the current process is a re-exec child for a specific file/line/index, and selects the concrete implementation based on platform and `death_test_style`.

The parent side calls `AssumeRole()`. In fast POSIX mode, `NoExecDeathTest` warns if multiple threads are detected, creates a pipe, captures stderr, flushes logs, forks, and returns `EXECUTE_TEST` in the child or `OVERSEE_TEST` in the parent. In threadsafe POSIX mode, `ExecDeathTest` builds a child argv with a narrowed `--gtest_filter` and an `--gtest_internal_run_death_test` payload, then uses clone/fork/spawn plus exec to restart the binary. Windows and Fuchsia use their own handle/socket/job/process setup but follow the same parent-oversees-child model.

After execution, `DeathTestImpl::ReadAndInterpretStatusByte()` reads the child status byte. EOF means the child died, while explicit bytes mean the statement returned, threw, lived, or hit an internal error. `DeathTestImpl::Passed()` combines the process status predicate, the child outcome, and stderr matcher output to build diagnostics.

## Dependencies

The file depends on public death-test and message headers, matcher support, internal string helpers, platform macros from `gtest-port.h`, and `src/gtest-internal-inl.h` for `UnitTestImpl`, flag parsing helpers, injectable argv, stderr capture, thread counting, and internal-run flag access. It also depends heavily on OS APIs: POSIX `pipe`, `fork`, `execv`, `waitpid`, `mmap`, `clone`, QNX `spawn`, Windows handles/process APIs, and Fuchsia fdio/zx APIs.

## Integration points

This file is reached by `EXPECT_DEATH`, `ASSERT_DEATH`, `EXPECT_EXIT`, and related macros. It integrates with `UnitTestImpl` to identify the current test, count death tests, suppress event forwarding in subprocesses, preserve original working directory for exec-style reruns, and parse internal child flags during initialization. It uses `gtest-matchers.cc` string matcher constructors for expected stderr matching and `gtest-port.cc` stream-capture helpers for child stderr collection.

## Risks

Death tests sit on process and threading boundaries. Risks include deadlocks after `fork()` in multithreaded programs, descriptor or handle leaks, incorrect close-on-exec flags, races when capturing stderr, platform-specific process status interpretation, and child processes accidentally running the wrong death test if file/line/index parsing changes. The internal status protocol is intentionally small; unexpected bytes are fatal because they indicate parent-child protocol corruption.

## Test/build signals

Build signals are highly platform dependent: the file should compile under the relevant `GTEST_HAS_DEATH_TEST` branch and the active OS branch. Runtime signals include passing GoogleTest death-test self-tests for fast and threadsafe styles, correct matching of exit codes/signals, stderr regex or matcher behavior, internal-run flag parsing, and reliable cleanup when child code returns, throws, dies normally, or reports internal errors.
