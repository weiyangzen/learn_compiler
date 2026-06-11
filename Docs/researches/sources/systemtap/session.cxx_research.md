# Research: sources/systemtap/session.cxx

Source group: `group-007661-99c1a5e87bd4`
Grouped report: `Docs/researches/groups/group-007661-99c1a5e87bd4_research.md`

## `sources/systemtap/session.cxx`
- Purpose: central implementation of `systemtap_session`, covering session initialization, command-line parsing, option validation, temp/cache directory management, kernel metadata loading, error formatting, privilege/server auto-selection, and coloring.
- Important symbols: constructors initialize a very large session state surface; `parse_cmdline()` and `check_options()` encode most CLI semantics; `parse_cmdline_runtime()` selects `kernel`/`dyninst`/`bpf`; `parse_kernel_config/exports/functions()` populate kernel metadata; `modules_must_be_signed()`, `get_mok_info()`, and `enable_auto_server()` drive signed-module/server behavior.
- Dependencies/config: deeply tied to many subsystems via headers (`cache`, `translate`, `buildrun`, `rpm_finder`, `cmdline`, `tapsets`, etc.), libdwfl, NSS, readline/monitor/json feature macros, environment variables like `SYSTEMTAP_TAPSET`, `SYSTEMTAP_RUNTIME`, `SYSTEMTAP_DIR`, `SYSTEMTAP_SIGN`, `SYSTEMTAP_COLORS`, and system files under `/lib/modules`, `/proc`, `/sys`.
- Integration role: effectively the runtime/session nucleus for the translator/driver; most front-end behavior flows through this object before later passes elaborate, translate, compile, or run scripts.
- Risks/study notes: ctor/copy-ctor must stay manually synchronized with `session.h`; option parser mixes validation, side effects, and user messaging, so regressions are easy when adding flags; `create_tmp_dir()` casts away constness on `string::c_str()` for `mkdtemp`, which is undefined behavior in standard C++; several behaviors depend on build-time feature macros and privilege level interactions, so test matrices matter.
