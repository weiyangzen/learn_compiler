# Research: sources/systemtap/configure.ac

Source group: `group-007647-dc95a6e314a3`
Grouped report: `Docs/researches/groups/group-007647-dc95a6e314a3_research.md`

## `sources/systemtap/configure.ac`
- Purpose: top-level Autoconf script for SystemTap 5.5. It discovers toolchains, optional libraries, interpreter variants, feature gates, install paths, and emits `config.h`, generated scripts, and many `Makefile`s/sub-configures.
- Important configuration: dual Python detection is unusually explicit. `PYTHON` is forced toward Python 2 via `_AM_PYTHON_INTERPRETER_LIST`, `PYTHON3` is discovered separately, and `preferred_python` drives the shebang substitution for `dtrace.in`. Many compile-time defines originate here: `HAVE_LIBSQLITE3`, `HAVE_NSS`, `HAVE_OPENSSL`, `HAVE_DYNINST`, `ENABLE_SDT_PROBES`, `HAVE_LANGUAGE_SERVER_SUPPORT`, `HAVE_BPF_DECLS`, `HAVE_JAVA`, `STAP_EXTRA_VERSION`, `STAP_PREFIX`, and others.
- Dependencies: hard requirements include C/C++ compilers and, when translator builds are enabled, elfutils/libdw/libelf. Optional subsystems are gated by pkg-config or header/library probes for debuginfod, sqlite3, NSS, OpenSSL, Avahi, RPM, Dyninst, libvirt, libxml2, json-c, ncurses, SELinux, Java tooling, etc. Documentation paths depend on `latex`, `dvips`, `ps2pdf`, `xmlto`, and optionally `fop`.
- Integration role: this file is the contract between platform capabilities and the C++/Python sources in this subset. `coveragedb.*` is compiled only when `HAVE_LIBSQLITE3` is defined. `cscommon.*` and major parts of `csclient.*` rely on `HAVE_NSS`. `dtrace.in` becomes an executable script with a Python 2/3 shebang derived here. `dwarf_wrappers.*` depend on the elfutils minimums enforced here.
- Risks: feature logic is broad and stateful, so cached probes and cross-compilation edge cases can be subtle. Python 2 support is still first-class here, which is operationally fragile on modern systems. Some probes assume executable test programs or command availability rather than pure compile checks. String-based version checks elsewhere depend on the protocol/version values configured here.
- Study notes: trace any `#ifdef HAVE_*` in C/C++ back to this file first. The generated artifacts list near the end shows which scripts/binaries are configure-time products and which subdirectories are always configured.
