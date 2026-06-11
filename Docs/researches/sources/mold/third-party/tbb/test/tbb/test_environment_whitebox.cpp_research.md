# Research: sources/mold/third-party/tbb/test/tbb/test_environment_whitebox.cpp

Source group: `group-007418-ce7012d2ae30`
Grouped report: `Docs/researches/groups/group-007418-ce7012d2ae30_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_environment_whitebox.cpp`
- **Purpose:** White-box tests for internal environment-variable parsers in `src/tbb/environment.h`.
- **Important symbols/config:** `environment_variable_name` is the mutable test key. `large_length` is OS-dependent (`32000` on Windows, otherwise `1000000`). `alternative_env_variable_checker` is overloaded to mirror expected bool and integral parsing. `initialize_cases()` builds valid, invalid, overflow, and randomized inputs.
- **Dependencies:** `utils::SetEnv` mutates the process environment; parsing is exercised through `tbb::detail::r1::GetBoolEnvironmentVariable` and `GetIntegralEnvironmentVariable`. Random fuzzing uses deterministic `utils::FastRandom<> rnd(12345)`.
- **Integration role:** Validates internal config parsing rules that likely feed runtime/environment tuning elsewhere in TBB. It checks whitespace handling, malformed strings, negatives, overflow, and huge values.
- **Risks:** Disabled for Win8UI because environment access is restricted. The tests mutate global process state and rely on duplicated parsing logic in the test for expected values, so they can mirror implementation bugs if both evolve together.
- **Study notes:** Sentinel “wrong” results are `false` for bool and `-1L` for integral. The random cases are not arbitrary fuzz only; they are compared against the local checker to lock parser semantics.
