# Research: sources/mold/third-party/zlib/os400/make.sh

Source group: `group-007431-7b2bcbae26f1`
Grouped report: `Docs/researches/groups/group-007431-7b2bcbae26f1_research.md`

## `sources/mold/third-party/zlib/os400/make.sh`
Purpose: OS/400 build/install script that replaces make with shell-driven object creation, header installation, binding-directory assembly, and service-program packaging. Important configuration lives in the top tunables (`TARGETLIB`, `STATBNDDIR`, `DYNBNDDIR`, `SRVPGM`, `IFSDIR`, `TGTCCSID`, `TGTRLS`, etc.), while core procedures are `action_needed()`, `make_module()`, `db2_name()`, and `copy_hfile()`. Dependencies are OS/400 `system` commands, `treebuild.xml`, header/source files, and DB2/IFS naming conventions; risks are strong platform specificity, shell/`sed` parsing fragility, and hidden coupling to the repository layout and XML source manifest.
