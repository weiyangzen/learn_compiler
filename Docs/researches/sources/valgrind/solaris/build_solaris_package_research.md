# Research: sources/valgrind/solaris/build_solaris_package

## Purpose
This Korn shell script builds and publishes a Solaris IPS package named `valgrind` from a supplied Valgrind source checkout, using the checkout's current Git commit as the source revision.

## Important APIs/Data Structures
Important shell functions are `usage`, `fail`, `remove_dirs`, `create_dirs`, `export_sources`, `modify_ips_manifest`, `run_autogen`, `run_configure`, `run_make_docs`, `run_make_man_pages`, `run_make`, `run_make_install`, `run_pkglint`, and `publish_package`. Key variables include `GITREPO`, `TMPDIR`, `SRCDIR`, `INSTALLDIR`, `IPS_MANIFEST`, `source_directory`, `repo_uri`, and `lint_repo_uri`.

## Control Flow
It parses `-p`, `-s`, and optional `-r`; derives a lint repository from `pkg publisher` when omitted; clears and recreates `/var/tmp/valgrind-build`; clones Valgrind, checks out the source commit, patches the IPS manifest date token, runs autogen/configure/build/docs/install, runs `pkglint`, publishes with `pkgsend`, then removes the temporary tree.

## Dependencies
Depends on Solaris 11 tooling, IPS commands, Git, Autotools, GCC/g++, DocBook tooling, make, and network access to `https://sourceware.org/git/valgrind.git/`. It assumes Korn shell features such as `[[ ]]` and arithmetic evaluation.

## Integration Points
Integrates with Solaris IPS repositories and Valgrind's Autotools build. It writes into the manifest under `solaris/valgrind.p5m` inside the cloned source and installs into a temporary DESTDIR before publication.

## Risks
The script removes `$TMPDIR`, so changing that variable is dangerous. It clones from the hardcoded upstream repository even though the commit is discovered from `-p`, so local-only commits will not build unless available upstream. `sed -i` behavior is Solaris-sensitive. The script uses `return 0` at top level, which only works when sourced in some shells and may be problematic when executed.

## Test/Build Signals
Successful signals are logs under `$TMPDIR`, a clean `pkglint`, and successful `pkgsend publish`. Failures call `fail` and leave `$TMPDIR` for inspection until final cleanup is reached.
