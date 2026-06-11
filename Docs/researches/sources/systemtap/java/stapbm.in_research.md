# Research: sources/systemtap/java/stapbm.in

Source group: `group-007651-8e8ce225964e`
Grouped report: `Docs/researches/groups/group-007651-8e8ce225964e_research.md`

## `sources/systemtap/java/stapbm.in`
**Purpose:** Shell front-end that installs/uninstalls Byteman rules against a target JVM and loads the SystemTap Java helper jar. **Important symbols/config:** Parses `install`/`uninstall` and `install31`/`uninstall31`, resolves JVMs via `jps`, maintains a per-host/pid portfile under `$SYSTEMTAP_DIR/java`, generates a temporary `.btm` rule with `echo_bytemanrule`, and submits it with `bmsubmit`. **Dependencies/integration:** Depends on bash, `jps`, `bminstall`, `bmsubmit`, `ss`, `flock`, the installed `HelperSDT.jar`, and Byteman’s attach agent; its generated rules invoke the native helper methods declared above. **Risks/study notes:** Many expansions are unquoted, PID-name lookup uses `grep` on user input, the port reuse check is shallow, and the retry path `exec "$@"` appears to exec the argument list as a program rather than re-invoking the script, which is worth validating.
