# Research: sources/llvm-project/llvm/utils/crosstool/create-snapshots.sh

Source group: `group-007286-4193c8f13c0f`
Grouped report: `Docs/researches/groups/group-007286-4193c8f13c0f_research.md`

## `sources/llvm-project/llvm/utils/crosstool/create-snapshots.sh`
Purpose: Creates versioned `llvm-$REV.tar.bz2` and `llvm-gcc-4.2-$REV.tar.bz2` tarballs from LLVM SVN. Important logic is `getLatestRevisionFromSVN`, `createTarballFromSVN`, and export of `llvm` and `llvm-gcc-4.2` trunks from `http://llvm.org/svn/llvm-project`; integration is with the old crosstool builder above. Risk/study: this is entirely tied to deprecated SVN-era infrastructure and assumes direct network access plus destructive cleanup of export directories.
