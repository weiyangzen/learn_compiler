# Research: sources/meson/tools/cmake2meson.py

## Purpose
- Implements Python helper behavior for a Meson maintenance tool.
- It is invoked by Meson as a script, wrapper, generator, checker, or maintenance command depending on the fixture.

## Important APIs/Data Structures
- Functions: `__init__`, `lex`, `getsym`, `accept`, `expect`, `statement`, `arguments`, `parse`, `token_or_group`, `convert_args`, `write_entry`, `convert`, `write_options`.
- Classes: `Token`, `Statement`, `Lexer`, `Parser`, `Converter`.
- Imports: `typing`, `pathlib`, `sys`, `re`, `argparse`.

## Control Flow
- A `__main__` guard controls script execution.
- Exit status follows normal Python completion or raised exceptions.
- Arguments/environment/files are interpreted according to the surrounding Meson custom target/test/wrapper setup.

## Dependencies
- Depends on the Python standard library modules listed above.
- Input/output paths are supplied by Meson command arrays or the test harness.
- No project-wide imports were used for this report beyond this listed file.

## Integration Points
- Integrated from `sources/meson/tools/cmake2meson.py` as a helper executable/script.
- Meson may use it during configure, build generation, custom target execution, dist handling, test execution, or cross-wrapper simulation.
- Its stdout/stderr/exit code or generated files form the observable build/test signal.

## Risks
- Argument ordering and relative-path assumptions are fragile in Meson fixtures.
- Changing exit behavior can invert pass/fail expectations.
- Generated file contents, environment checks, and wrapper behavior must remain deterministic across platforms.

## Test/Build Signals
- Script signal: invocation should finish with expected exit code and side effects.
- Build/test signal: Meson targets/tests depending on this helper should observe expected generated files or environment values.
- Source size signal: 318 lines.
