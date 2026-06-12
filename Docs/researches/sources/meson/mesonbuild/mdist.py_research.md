# Research: sources/meson/mesonbuild/mdist.py

## purpose

`mdist.py` implements `meson dist`, creating release archives from Git or Mercurial projects, optionally including used subprojects, running dist scripts, testing one generated archive, and writing SHA-256 checksum files.

## important APIs/data structures

- `add_arguments(parser)` defines builddir, dirty-tree policy, archive formats, subproject inclusion, test skipping, and parallelism.
- `Dist` is an abstract dataclass with dist paths and `run_dist_scripts()`.
- `GitDist` and `HgDist` implement repository-specific archive creation.
- `check_dist(...)` unpacks a package, runs setup/build/test/install, and cleans successful checks.
- `determine_archives_to_generate(options)` validates `--formats`.
- `run(options)` is the command entry point.

## control flow

`run()` validates `meson-private/build.dat`, loads the build, activates VS environment, computes `project-version` dist name, resolves archive formats, collects included subprojects with wrap metadata, then chooses Git or Mercurial implementation. Git mode checks dirty index, uses `git archive` through a temporary tar stream, handles repositories nested inside a parent Git root, recursively adds checked-out submodules at recorded SHAs, copies non-Git subprojects, runs dist scripts, creates requested archives with `shutil.make_archive`, and removes the unpacked distdir. Mercurial mode uses `hg archive` and manually compresses tar outputs for xz/bz2/gz or invokes hg zip. If tests are enabled, one archive is unpacked and checked through Meson setup, ninja build, ninja test, and ninja install under DESTDIR.

## dependencies

The module depends on `Environment`, `detect_ninja`, Git helpers from `mesonlib`, `msetup.add_arguments`, `wrap`, `build`, `cmdline`, `run_exe`, and platform-safe tree removal. Standard dependencies include `tarfile`, `tempfile`, `hashlib`, `shlex`, `subprocess`, and archive/compression modules.

## integration points

`dist_scripts` from the build definition are run with `MESON_DIST_ROOT`, source/build roots, project-specific roots, and `MESONREWRITE`. Setup command-line options are recovered from the build directory and passed into dist checks with backend forced to ninja and wrap mode adjusted when including subprojects. Archive output lands in `meson-dist` under the build root.

## risks

Dirty repository handling exits the whole process unless `--allow-dirty` is set. Git submodule states `+` and `U` are treated as dirty; unchecked-out submodules are only warned and omitted. `determine_archives_to_generate` checks `len(i)` after the loop, which reflects only the last comma-separated item. Dist checks only the first archive. Mercurial dist scripts are unsupported.

## test/build signals

Tests should cover Git root/subdir archive behavior, dirty-tree policy, submodule inclusion, subproject inclusion, dist-script environment, all archive formats, checksum content, and dist check failure paths for setup/build/test/install. Build signals are created archive names, `.sha256sum` files, and `Distribution package ... tested` output.
