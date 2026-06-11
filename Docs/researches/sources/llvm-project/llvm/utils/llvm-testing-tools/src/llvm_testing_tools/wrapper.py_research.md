# Research: sources/llvm-project/llvm/utils/llvm-testing-tools/src/llvm_testing_tools/wrapper.py

Source group: `group-007293-f162c2e81485`
Grouped report: `Docs/researches/groups/group-007293-f162c2e81485_research.md`

## `sources/llvm-project/llvm/utils/llvm-testing-tools/src/llvm_testing_tools/wrapper.py`
- Purpose: generic console-script wrapper that dispatches to packaged test binaries by executable basename.
- Important symbols/config: `run_test_tool`, `importlib.resources.files("llvm_testing_tools").joinpath("binaries")`, `subprocess.run`.
- Dependencies: packaged binary payloads, `sys.argv[0]` naming, Python stdlib.
- Integration role: one wrapper implementation serves multiple console scripts declared in `pyproject.toml`.
- Risks: does not set `check=True`; errors propagate only through returned exit code. Assumes the entry-point name exactly matches a packaged binary filename.
- Study notes: stdin is forwarded, but stdout/stderr are inherited implicitly from the parent process.
