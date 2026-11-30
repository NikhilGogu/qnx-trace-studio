# Second-machine run, 30 Nov 2026

One run of the README's commands, the traceprinter comparison, the CI script, the tests and the codelab on a second machine, from a clean clone. Counts only: measured times (latencies, maxima, shares) are left out.

| | |
|---|---|
| Commit | `235ee70` (v0.4.0, main on 30 Nov 2026). The code is the same at `15ebeb3`, which changed only CHANGELOG.md, README.md, docs/VALIDATION.md and the codelab |
| Machine | 8-core x86_64 cloud virtual machine with KVM, Ubuntu 22.04.5 LTS, Linux 6.8, QEMU 6.2.0, Python 3.10.12 |
| QNX | SDP 8.0: `qcc` 12.2.0, `mkqnximage`, `traceprinter` |
| Guests | fresh targets made with `mkqnximage --type=qemu --arch=x86_64`: `QNX noname 8.0.0 2026/06/05-16:26:03EDT x86pc x86_64`; `pidin info`: 2 processors, 1023 MB |
| Installed for the run | a venv with `pip install .` and pytest (perfetto 0.59.1); nothing system-wide |

## Results

| Command | Exit | Counts |
|---|---|---|
| `source ~/qnx800/qnxsdp-env.sh && make -C workload` | 0 | 9 programs, no warnings |
| on a fresh target: `sh /tmp/ts/bin/run_scenarios.sh /tmp/ts/bin /tmp/ts/out prio_fixed prio_inherit` | 0 | `prio_fixed`: hi missed its 5000 us deadline in 20 of 20 requests; 22,075 events, 692 exchanges, 679 trustworthy. `prio_inherit`: 0 of 20; 23,963 events, 705 exchanges, 697 trustworthy. Both in wide mode, no lost events |
| `python3 tools/validate_all.py <the two new captures>` | 0 | 4 PASS. prio_fixed: 22,075 events identical to `traceprinter`, 68,824 argument values compared, 0 mismatches, 40 of 40 logged requests matched. prio_inherit: 23,963 events, 75,576 values, 0 mismatches, 40 of 40 |
| `python3 tools/validate_all.py tests/data` | 0 | 24 PASS, `13 captures, all checks passed`: 369,402 events identical, 0 in one tool only, 1,097,066 argument values compared, 0 mismatches; 760 of 760 logged requests matched in the 11 captures with workload logs |
| `tracestudio check prio_fixed.kev --deadline hi@ts_psrv=5000 --no-inversions --client ts_pload/ --junit <file>` | 1 | PASS trace integrity (679 of 692 trustworthy); FAIL deadline (20 of 20); FAIL inversions (20 suspected, 119 exchanges checked, 0 with insufficient evidence); `check: 3 assertions, 2 failed`. JUnit: 3 tests, 2 failures |
| the same on `prio_inherit.kev` | 0 | 3 PASS (0 of 20; 0 suspected, 118 checked, 0 with insufficient evidence); `check: 3 assertions, 0 failed`. JUnit: 3 tests, 0 failures |
| `tracestudio analyze prio_fixed.kev --deadline hi=5000` | 0 | 20 of 20 requests to ts_psrv over the deadline; 20 suspected inversions; 1 with insufficient evidence |
| `tracestudio convert prio_fixed.kev`, loaded in TraceProcessor 0.59.1 | 0 | 17,261 slices, 154 threads, 31 processes, 1,522 flows, 3,314 scheduling slices; 0 error or data-loss stats, 0 negative durations |
| `tools/ci_qemu_check.sh prio_fixed --deadline hi@ts_psrv=5000 --no-inversions --client ts_pload/` | 1 | the script's own fresh target and capture: PASS trace integrity (679 of 690); FAIL deadline (20 of 20); FAIL inversions (20 suspected, 119 checked, 1 with insufficient evidence); `check: 3 assertions, 2 failed`; JUnit 3 tests, 2 failures; the target was stopped at the end |
| `TS_REQUIRE_ALL=1 venv/bin/python -m pytest tests -q` | 0 | 132 passed, 0 failed, 0 skipped |
| `TS_REQUIRE_ALL=1 venv/bin/python tests/test_tracestudio.py` | 0 | 132 `ok` |

The CI script's capture had 1 exchange with insufficient evidence: `ts_pload/tid1 -> procnto`, a request handed off between two of procnto's threads. The gate fails on that capture for the deadline and the 20 inversions as well.

## Codelab walk

codelab/find-priority-inversion.md as it is at `235ee70`, every block in order, in a fresh lab directory on a fresh target. The 3 "Check:" lines held:

| Check | Seen |
|---|---|
| `uname -a` on the target | the same line as the codelab's sample |
| `tracestudio info fixed.kev` | wide mode, no losses, 0 dropped events, the tracelogger line present; 21,499 events, 684 exchanges, 676 trustworthy |
| Clean up | the lab directory gone; no QEMU process left |

Along the way: `analyze` named 20 of 20 requests to ts_psrv over the deadline and 20 suspected inversions on the fixed-priority channel; `diff` of the fixed and the inheriting capture showed 20 of 20 to 0 of 20 and 20 inversions to 0; `check` exited 1 on the fixed capture and 0 on the inheriting one. The fast-mode aside gave 20 with insufficient evidence, as the codelab says it does. The Perfetto steps were checked on the converted trace with TraceProcessor.

## Deviations

- The codelab's lab directory and target had names of their own.
- The host-key question at the first `ssh` was answered yes.
