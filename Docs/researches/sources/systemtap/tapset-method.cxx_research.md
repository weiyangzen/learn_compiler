# Research: sources/systemtap/tapset-method.cxx

Source group: `group-007666-d3813a0641ab`
Grouped report: `Docs/researches/groups/group-007666-d3813a0641ab_research.md`

## `sources/systemtap/tapset-method.cxx`
- Purpose: implements Java method probes by generating synthetic begin/end/error and SDT marker probes around a Byteman-based JVM instrumentation workflow.
- Important symbols/config:
  - Probe syntax pieces: `java`, `class`, `method`, optional `.return`, optional `:LINE` suffix inside method string.
  - `java_details_inspection` scans probe bodies for `sprint_java_backtrace` / `print_java_backtrace`; that drives insertion of extra backtrace helper probes.
  - `java_builder::build()` validates method signature syntax, line-vs-return exclusivity, parameter count limit (`<=10`), JVM target selection, and compatibility mode (`stap31` ABI suffix).
  - Uses `PKGLIBDIR/libHelperSDT.so` and external tool `stapbm install...` / `stapbm uninstall...`.
- Dependencies:
  - Session/parser infrastructure, synthetic probe parsing (`parse_synthetic_probe`), probe derivation, `strverscmp`, `fnmatch`, `staptree` visitor machinery.
  - Runtime integration with Byteman and HelperSDT shared library markers.
- Integration role:
  - Converts one high-level Java probe into:
    - a process/provider/mark probe on `HelperSDT` for method events,
    - optional backtrace helper probes,
    - a `begin` probe to install Byteman rules,
    - an `end,error` probe to uninstall them.
- Risks:
  - A lot of string-built code is synthesized; correctness depends on marker ABI, helper library paths, and shell command construction remaining aligned.
  - Backtrace support is implicit based on body inspection, which is convenient but subtle.
  - Method parsing is brittle: line-number extraction and argument counting are manual string operations.
- Study notes:
  - Follow the generated `rule_name` concept carefully; it is the identity key that ties JVM-side instrumentation back to the right SystemTap handler.
  - This file is a good example of tapset builders composing multiple synthetic probes around one user probe.
