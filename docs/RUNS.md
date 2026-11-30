# Run records

Each run of trace-studio against QNX captures that has a record in this repository, newest first. Counts only.

## 30 Nov 2026, evening: seeded regressions, damage test, CI script, devb-eide

- Commit: `15ebeb3`
- Machine: second machine, an 8-core x86_64 cloud virtual machine with KVM, Ubuntu 22.04.5, QEMU 6.2.0, QNX SDP 8.0; fresh QNX 8.0.0 x86_64 targets, 2 CPUs and 1 GB
- Commands: three rounds of the 17 seeded scenarios with `workload/run_scenarios.sh`, scored by `tools/seeded_regressions.py`; `tools/loss_injection.py tests/data --seeds 10`; `tools/ci_qemu_check.sh prio_fixed ...`; nine captures of a priority-30 `dd` on devb-eide beside two busy loops, checked with `tracestudio check`, `analyze`, `diff` and `traceprinter`
- Counts: seeded set, 51 captures: both gates fail 30 of 30 bug captures, the planted cause named in 28 of 30, 2 of 21 controls failing (the deadline-only gate: 1). Damage test: 1,203 damaged copies, equal to the "after" columns of VALIDATION.md. CI script: exit 1. devb-eide: a `--max-latency` gate fails 3 of 3 captures with the loops above the driver, and passes 3 of 3 controls and 3 of 3 runs with the driver's documented `priority=` raised above the loops; no inversion named
- Record: [runs/2026-11-30-second-machine.md](runs/2026-11-30-second-machine.md)

## 30 Nov 2026, afternoon: traceprinter comparison, check, CI script, tests, codelab

- Commit: `235ee70` (v0.4.0)
- Machine: the second machine, as above
- Commands: `tools/validate_all.py tests/data` and on two fresh captures; `tracestudio check`, `analyze`, `convert`; `tools/ci_qemu_check.sh`; the test suite with `TS_REQUIRE_ALL=1`; codelab/find-priority-inversion.md
- Counts: 13 checked-in captures: 369,402 events identical to traceprinter, 1,097,066 argument values compared, 0 mismatches; `check` exits 1 on `prio_fixed` and 0 on `prio_inherit`; 132 tests passed; codelab: 3 of 3 Checks
- Record: [runs/2026-11-30-second-machine.md](runs/2026-11-30-second-machine.md)

## Earlier records

- The traceprinter comparison, the seeded regressions and the loss injection of 18 Nov 2026: [VALIDATION.md](VALIDATION.md)
