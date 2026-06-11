# Research: sources/systemtap/configure

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/systemtap/configure`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/systemtap/configure/chunk-d865515e0c90-00001-of-00002_research.md` |
| 2 | 262144-506756 | `Docs/researches/chunks/sources/systemtap/configure/chunk-d865515e0c90-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-d865515e0c90-00001-of-00002`

## `sources/systemtap/configure`

**Purpose:** Generated GNU Autoconf 2.72 shell script configuring `systemtap 5.5`. This chunk covers initialization, option parsing, help/version output, core Autoconf/Automake probes, compiler/toolchain discovery, gettext/NLS setup, large-file/year-2038 checks, and the start of libiconv discovery.

**Important symbols/configuration:** Defines package identity (`PACKAGE_NAME`, `PACKAGE_VERSION`, `VERSION`), installation directories, `ac_subst_vars`, `ac_user_opts`, and precious environment variables such as `CC`, `CFLAGS`, `CPPFLAGS`, `CXX`, `LDFLAGS`, `LIBS`, `PKG_CONFIG`, and per-library `*_CFLAGS`/`*_LIBS`. Visible feature/package switches include `--enable-Werror`, `--enable-sdt-probes`, `--enable-sqlite`, `--enable-translator`, `--enable-crash`, docs/server/virt/monitor toggles, `--enable-year2038`, and dependencies like debuginfod, NSS, OpenSSL, Avahi, Dyninst, libvirt, Python probe support, BPF, SELinux, Java, and extra version strings.

**Dependencies:** Requires POSIX-ish shell behavior and auxiliary build files: `config.rpath`, `ar-lib`, `compile`, `missing`, `install-sh`, `config.guess`, and `config.sub`. Detects `make`, `awk`, `sed`, `grep`/`egrep`, `pkg-config`, `gcc`/`clang`/`cc`, C++ compilers, `ar`, `ranlib`, `strip`, gettext tools (`msgfmt`, `gmsgfmt`, `xgettext`, `msgmerge`), linker `ld`, and archive/tar tooling. It also prepares for recursive configuration of `testsuite`.

**Integration role:** This is the top-level build gate. It canonicalizes build/host/target triplets, determines cross-compilation status, validates source/build directories, writes `config.log` and `confdefs.h`, chooses compilers and dependency modes, configures Automake variables, and emits preprocessor defines such as `HAVE_STDIO_H`, `STDC_HEADERS`, feature-source macros (`_GNU_SOURCE`, `_FILE_OFFSET_BITS=64`, etc.), and function availability macros for `ppoll` and `openat`.

**ABI/binary-tooling relevance:** The script determines executable/object suffixes (`EXEEXT`, `OBJEXT`), C/C++ language standard flags, `AR` interface style, `RANLIB`, `STRIP`, linker identity, shared-library extension/name conventions, rpath behavior, library directory stem (`lib`, `lib64`, Solaris variants), large-file support, and optional 64-bit `time_t` behavior via `_TIME_BITS=64` when `--enable-year2038` is requested.

**Risks:** It is generated, so manual edits are fragile and should usually happen in Autoconf inputs, not here. The script executes compiler/linker probes and sometimes runs compiled programs unless cross-compiling. Cached precious variables are treated strictly; changing `CC`, flags, or library vars between cached runs can abort configuration. Several checks depend on filesystem timestamp behavior, `ls -t`, shell semantics, and PATH order. This chunk ends mid-libiconv search, so later library resolution and final output generation are not visible here.

**Study notes:** Read this as build-system behavior, not hand-authored application logic. The most useful map is: option parsing -> source/build sanity -> toolchain discovery -> compiler standard checks -> dependency tracking -> headers/functions/features -> localization/linker/library discovery. For troubleshooting builds, `config.log`, cache variables, `confdefs.h`, and selected substitutions in `ac_subst_vars` are the key artifacts.

### Chunk 2: `chunk-d865515e0c90-00002-of-00002`

## `sources/systemtap/configure`

This chunk is the latter half of a generated GNU Autoconf `configure` script for SystemTap. It performs platform and dependency discovery, sets `config.h` feature macros, computes Makefile conditionals, records substitution variables, generates `config.status`, and recurses into `testsuite`.

Important configuration areas visible:

- Internationalization: detects `iconv`, GNU gettext in libc or `libintl`, CoreFoundation helpers on macOS, and sets `HAVE_ICONV`, `ENABLE_NLS`, `HAVE_GETTEXT`, `HAVE_DCGETTEXT`, `LIBINTL`, `LTLIBINTL`, `INTLLIBS`, `POSUB`.
- Python: explicitly searches for Python 2.6+ as `PYTHON`, Python 3 as `PYTHON3`, defines `PYTHON_BASENAME`, `PYTHON_EXISTS`, `PYTHON3_BASENAME`, `PYTHON3_EXISTS`, computes install dirs, and passes Python paths into the testsuite subconfigure.
- Compiler/toolchain: checks optional `-Werror`, prologue defaults, SDT probe defaults, C++11 support, fallback `-std=c++0x`, `-faligned-new`, GCC >= 8 language server support, assembler section flag support for `"?"` and `"R"`, and undeclared builtin detection behavior.
- Core binary/tooling dependencies: checks `libdebuginfod >= 0.179`, `sqlite3 > 3.7`, `elfutils`/`libdw`, `libelf`, `rpm`/`rpmdb`/`rpmio`, `readline`, `Dyninst`, `TBB`, Boost headers/libs, BPF declarations from `<linux/bpf.h>`, SELinux, NSS, OpenSSL, Avahi, libvirt, libxml2, json-c, ncurses, Java tooling, and Python probe headers.
- Generated macros include `HAVE_LIBDEBUGINFOD`, `METADATA_QUERY_ENABLED`, `HAVE_LIBSQLITE3`, `HAVE_LIBDW`, `HAVE_LIBELF`, `HAVE_DYNINST`, `HAVE_LIBVIRT`, `HAVE_LIBXML2`, `HAVE_BPF_DECLS`, `HAVE_BPF_PROG_TYPE_RAW_TRACEPOINT`, `HAVE_SELINUX`, `HAVE_JSON_C`, `HAVE_MONITOR_LIBS`, `HAVE_JAVA`, `STAP_EXTRA_VERSION`, `STAP_PREFIX`, and `NEED_BASE_CLIENT_CODE`.
- Build conditionals are materialized as `*_TRUE` / `*_FALSE` pairs for Automake, such as `BUILD_TRANSLATOR`, `BUILD_CRASHMOD`, `BUILD_DOCS`, `BUILD_SERVER`, `HAVE_DYNINST`, `BUILD_VIRT`, `HAVE_PYTHON*_PROBES`, `HAVE_MONITOR_LIBS`, and others.

Dependencies are discovered through a mix of `pkg-config`, direct link tests, header compile tests, executable path searches, and small compile/run probes. Link-sensitive checks are especially important here: `stap_LIBS`, `staprun_LIBS`, and `stapbpf_LIBS` are assembled from `libdw`, `libelf`, RPM libraries, and optional components. Dyninst discovery manually probes distro paths like `/usr/lib64/dyninst`, `/usr/lib/dyninst`, and `${libdir}/dyninst`, or uses a user-provided prefix.

Integration role: this script is the main build feature gate. It decides which SystemTap subcomponents are built, which generated files are emitted, which scripts are made executable, and which feature macros downstream C/C++ code will see through `config.h`. It also configures documentation, init scripts, Java helpers, Python/Jupyter pieces, `staprun`, `stapbpf`, `stapdyn`, and the testsuite.

Risks and maintenance notes:

- This is generated shell, so direct edits are fragile; source changes likely belong in `configure.ac` or included m4 macros, not this file.
- Python 2 is still deeply modeled, including Python 2 probe support and install paths; modern systems without Python 2 may rely on fallback behavior.
- Several optional features become hard failures when explicitly requested, but only warnings or silent disables in auto/check modes.
- Link ordering is significant for `libdw`, `libelf`, RPM, Dyninst, Boost, and TBB.
- Some checks execute tools, not just compile probes, such as `xmlto --with-fop`, Python snippets, and `pkg-config`.
- Cross-compilation paths include guesses, especially for `iconv`, so resulting feature decisions may be approximate.

Study notes: read this chunk as configuration policy rather than hand-written application logic. The key outputs to trace are `confdefs.h` defines, `*_LIBS` / `*_CFLAGS` substitutions, Automake conditionals, and `ac_config_files`. These determine the actual build graph and compiled feature surface.
