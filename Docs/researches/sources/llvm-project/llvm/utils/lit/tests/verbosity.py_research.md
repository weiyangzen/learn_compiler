# Research: sources/llvm-project/llvm/utils/lit/tests/verbosity.py

Source group: `group-007293-f162c2e81485`
Grouped report: `Docs/researches/groups/group-007293-f162c2e81485_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/verbosity.py`
- Purpose: exhaustive lit regression test for stdout/stderr verbosity controls, alias flags, and precedence between `--quiet`, `--verbose`, `--show-all`, `--test-output`, `--print-result-after`, `--progress-bar`, `--terse-summary`, and diagnostic filtering.
- Important symbols/config: the file is entirely `RUN:` and `FileCheck` directives; named check prefixes like `NO-ARGS`, `VERBOSE`, `QUIET`, `DEBUG`, `SHOW-ALL`, `RESULT-OFF`, and combination cases encode the expected UI contract.
- Dependencies: lit substitutions such as `%{lit}`, `%{inputs}`, `%t`; `FileCheck`; shell redirection; the `verbosity` input suite with five known-result tests and config diagnostics.
- Integration role: locks down user-visible reporting behavior for lit’s CLI and diagnostics pipeline, including stderr log filtering and summary shaping.
- Risks: high brittleness to formatting changes, wording tweaks, line ordering, and progress/summary interactions; many cases duplicate expected output, so behavior edits require broad synchronized updates.
- Study notes: precedence is tested both semantically and by option order; `--diagnostic-level` affects stderr only, while `--test-output` and `--print-result-after` independently control inline output vs result printing.
