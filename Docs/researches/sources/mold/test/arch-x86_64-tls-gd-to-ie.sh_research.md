# Research: sources/mold/test/arch-x86_64-tls-gd-to-ie.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-x86_64-tls-gd-to-ie.sh`
Checks TLS model relaxation from global-dynamic to initial-exec where allowed. Shared objects built normally, with `-no-relax`, and with `-z nodlopen` must all behave correctly, covering policy-dependent TLS optimization.
