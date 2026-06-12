# Research: sources/newlib-cygwin/depcomp

## Purpose
Portable Automake helper script that runs a compiler command while producing make dependency files as a side effect. It normalizes many compiler-specific dependency formats into the `.deps/*.P*` files consumed by Automake-generated Makefiles.

## Important APIs/Data Structures
- Required environment variables: `depmode`, `source`, and `object`.
- Optional environment variables: `DEPDIR`, `depfile`, `tmpdepfile`, `libtool`, `MAKEDEPEND`, and compiler command arguments passed as `PROGRAM [ARGS]`.
- Helper functions: `set_dir_from`, `set_base_from`, `make_dummy_depfile`, and `aix_post_process_depfile`.
- Shared state variables: `dir`, `base`, `tab`, `nl`, `upper`, `lower`, `digits`, `alpha`, `gccflag`, `dashmflag`, and `cygpath_u`.
- Supported dependency modes include `gcc3`, `gcc`, `aix`, `tcc`, `pgcc`, `hp2`, `tru64`, `msvc7`, `dashmstdout`, `makedepend`, `cpp`, `msvisualcpp`, `none`, and compatibility aliases such as `hp`, `xlc`, `dashXmstdout`, `msvcmsys`, and `msvc7msys`.

## Control Flow
The script first handles `--help` and `--version`, verifies that `depmode`, `source`, and `object` are set, and derives the destination dependency file from the object path when not supplied. It deletes any stale temporary dependency file before invoking the selected mode.

Several aliases are normalized before the main `case`: HP and IBM xlc are routed through GCC-style processing with different flags, `dashXmstdout` maps to `dashmstdout`, and MSYS-flavored Visual C++ modes change `cygpath_u` to a `sed` conversion.

Each dependency mode runs the compiler or preprocessor with mode-specific flags, checks the exit status, and rewrites the output into Automake's expected dependency format. Most modes also append dummy `header.h:` rules to avoid make failures after a header listed in a dependency file is deleted.

Modes that cannot create dependencies as a side effect, such as `makedepend`, `cpp`, and `msvisualcpp`, first compile normally and then run an additional dependency extraction command. The `none` mode simply `exec`s the compiler command with no dependency tracking.

## Dependencies
- POSIX shell plus standard utilities: `sed`, `tr`, `sort`, `rm`, `mv`, `mkdir`, `rmdir`, `sleep`, `expr`, and `cat`.
- Compiler support for dependency options such as `-MD`, `-MP`, `-MF`, `-M`, `+Maked`, `-showIncludes`, or preprocess output conventions depending on `depmode`.
- Optional `cygpath` for Visual C++ path conversion outside MSYS modes.
- Optional `makedepend` when `depmode=makedepend`.
- Libtool-aware modes depend on `--mode=compile` argument layout and `.libs/` output conventions.

## Integration Points
- Called from Automake-generated compile rules when dependency tracking is enabled.
- Produces dependency files that are later included by Makefiles, usually under `.deps` with `.Po`, `.Plo`, or related suffixes.
- Works with libtool compilation by passing compiler flags through `-Wc,` in modes that require it.
- Its mode names are also parsed by Automake's dependency detection macros, so placeholder cases such as `hp`, `xlc`, and MSYS aliases must remain recognizable even though they are normalized before the main case.

## Risks
- The command-line rewriting relies on portable shell `set`/`shift` patterns; changing argument handling can silently drop compiler options or sources.
- Dependency file names differ by compiler family, and parallel builds can race when a compiler writes fixed names. The `pgcc` mode has explicit locking because of this risk.
- Path rewriting for DOS/Windows drive letters and spaces is fragile and depends on sed expressions and `cygpath`.
- Dummy header targets are important for incremental builds; omitting them can make `make` fail after header deletion.
- Unsupported or incorrectly detected `depmode` values fail at compile time with `Unknown depmode`.

## Test/Build Signals
- `depmode=none` should run the compiler command unchanged.
- GCC-like modes should create the requested dependency file, move temporary output atomically, and include both object dependencies and dummy header rules.
- A failed compiler command should remove temporary dependency files and return the compiler's nonzero status.
- Libtool builds should find dependency output in the expected normal or `.libs/` location.
- Parallel compilation of the same source with `pgcc` should not corrupt the shared temporary `.d` file.
