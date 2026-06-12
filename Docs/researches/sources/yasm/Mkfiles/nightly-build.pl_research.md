# Research: sources/yasm/Mkfiles/nightly-build.pl

## Purpose
This Perl automation script creates dated Yasm CVS snapshots and a distribution tarball for a historical nightly build environment.

## Important APIs/Data Structures
Important variables are `$version`, `$todaydate`, `$snapshot_dir`, `$cvs_dir`, and `$build_dir`. It uses `system` calls for filesystem, CVS, tar, autogen, and `gmake distcheck` steps.

## Control Flow
It creates a dated snapshot directory, updates `latest` symlinks, archives the raw CVS tree, removes and recreates a checkout, archives the checkout, runs `./autogen.sh`, runs `gmake distcheck`, and copies generated tarballs to the snapshot directory.

## Dependencies
Depends on Perl, POSIX utilities, a specific filesystem layout under `/home/yasm`, CVS, Autotools, GNU make, and write access to public snapshot directories.

## Integration Points
Integrates source-control snapshots, distribution checks, and website artifact publication for legacy Yasm nightly releases.

## Risks
Hardcoded paths and CVS assumptions make it environment-specific. It removes directories and symlinks, so running it outside its intended account/layout is risky. Modern Git workflows likely bypass it.

## Test/Build Signals
Signals are generated tarballs and logs in the dated snapshot directory; failures die with the command status.
