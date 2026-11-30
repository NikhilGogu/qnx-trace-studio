# Second-machine runs, 30 Nov 2026

Two runs on a second machine, from clean clones: in the afternoon the README's commands, the traceprinter comparison, the CI script, the tests and the codelab at `235ee70`; in the evening the seeded regressions, the damage test, the CI script again and a capture of a QNX service under load, at `15ebeb3`. Counts only: measured times (latencies, maxima, shares) are left out.

| | |
|---|---|
| Commits | `235ee70` (v0.4.0) and `15ebeb3`, main on 30 Nov 2026. The code is the same at both; `15ebeb3` changed only CHANGELOG.md, README.md, docs/VALIDATION.md and the codelab |
| Machine | 8-core x86_64 cloud virtual machine with KVM, Ubuntu 22.04.5 LTS, Linux 6.8, QEMU 6.2.0, Python 3.10.12 |
| QNX | SDP 8.0: `qcc` 12.2.0, `mkqnximage`, `traceprinter` |
| Guests | fresh targets made with `mkqnximage --type=qemu --arch=x86_64`: `QNX noname 8.0.0 2026/06/05-16:26:03EDT x86pc x86_64`; `pidin info`: 2 processors, 1023 MB |
| Installed for the runs | a venv with `pip install .` and pytest (perfetto 0.59.1); nothing system-wide |

## Seeded scheduling regressions (evening, `15ebeb3`)

The workload built with `source ~/qnx800/qnxsdp-env.sh && make -C workload` (9 programs). One fresh target, three rounds of the 17 scenarios with `sh /tmp/ts/bin/run_scenarios.sh /tmp/ts/bin /tmp/ts/out/rN <scenario...>`, 51 captures, then `python3 tools/seeded_regressions.py r1 r2 r3 --md table.md --json rows.json` (exit 1: it exits 1 when there is a wrong cause or a failing control).

| | baseline | trace-studio |
|---|---|---|
| bug captures where the gate fails (of 30) | 30 | 30 |
| bug captures with a cause named (of 30) | 0 | 30 |
| bug captures with the expected cause (of 30) | 0 | 28 (8 of 10 bugs in every round) |
| wrong cause / insufficient evidence | none named | 2 / 0 |
| control captures where the gate fails (of 21) | 1 | 2 |

The two wrong causes are `mutex_chain_slowfixed` in round 1 and `mutex_chain_nopi` in round 3. In each, 19 of the 20 late requests name the planted cause (`ts_mslow/slow-rx` held up while `ts_mutex/hog` at 20 ran) and 1 names `devb-eide/eide_driver_thread` at priority 21 as the thread that held the CPU. The script counts a capture as correct only when every late request names the planted cause.

The two failing controls: `prio_inherit_late` in round 2, where 1 of hi's 20 requests missed the 5000 us deadline while the server ran lo's request ("server busy"), which the deadline-only gate failed as well; and `mutex_chain_hog` in round 2, with no late request and 0 suspected inversions but 1 request with insufficient evidence, which the strict gate does not allow (the case docs/VALIDATION.md describes for round 1 of 18 Nov).

Round 3's `pool_long_fixed` was taken twice: the first copy was cut short, because the target was stopped before the capture had reached its disk, and the second capture of the same scenario on the same target replaced it. The other 50 captures match the sizes the target reported.

## Damage test (evening, `15ebeb3`)

`python3 tools/loss_injection.py tests/data --seeds 10 --json <file>`, exit 0:

| | detectable damage | undetectable damage |
|---|---|---|
| damaged copies (skipped) | 780 (0) | 423 (97) |
| copies where loss is reported | 780 | 0 |
| copies where `check` passes although loss is reported | 0 | 0 |
| exchanges still called trustworthy | 502,678 | 290,739 |
| wrong links among them | 0 | 0 |
| suspected inversions: wrong / missed | 0 of 2,026 / 0 | 0 of 2,584 / 0 |
| mutex owners named: wrong | 0 of 2,945 | 0 of 1,626 |
| `validate` WRONG lines / crashes | 0 / 0 | 0 / 0 |

These are the numbers of the "after" columns in docs/VALIDATION.md, one for one.

## A QNX service under load: devb-eide (evening)

The setup is a configuration regression that any integrator can make: application threads placed above the disk driver's processing priority. QNX documents that priority: devb-eide's `priority=prio` option sets "the priority of the processing thread. The default is 21" (QNX OS 8.0 Utilities Reference, devb-eide, Options). On a fresh target, `pidin -p devb-eide irqs` shows the two IDE interrupts delivered as pulses at priority 21.

Each capture: the guest booted fresh, so the cache starts the same every time; `tracelogger -w -k 32 -b 128 -s 4` writing to /dev/shmem; two busy loops with `SCHED_FIFO`, one pinned to each CPU, for 2 s; `on -p 30 dd if=/dev/hd0 of=/dev/null bs=64k count=32 skip=1200`, the same device, size and offset every time; the capture script itself at priority 40. Nine captures: the loops at 20, 22, 20, 22, 20, 22; then, with the image rebuilt so that devb-eide starts with `eide priority=25`, three more with the loops left at 22.

The prediction, written down before the first capture: dd held up by devb-eide's `eide_driver_thread` at 21, ready while the loops at 22 hold both CPUs; nothing of the kind with the loops at 20.

| | loops at 20 (3 captures) | loops at 22 (3 captures) | loops at 22, devb-eide with `priority=25` (3 captures) |
|---|---|---|---|
| `tracestudio info` | wide mode, no losses, 0 dropped events | the same | the same |
| dd | 32 records in, 32 out | 32 records in, 32 out; in each capture one request to devb-eide waited until the loops ended | 32 records in, 32 out |
| `tracestudio check X.kev --max-latency dd/@devb-eide=100000` | exit 0 in 3 of 3 (0 of 106 requests over) | exit 1 in 3 of 3 (1 of 105 over) | exit 0 in 3 of 3 (0 of 106 over) |
| suspected inversions for dd | 0 | 0 | 0 |

`traceprinter` shows the whole chain in each of the three regression captures, by thread id: dd, at priority 30, REPLY-blocked on devb-eide; devb-eide's request thread (thread 14, 15 or 16) receives the read at 30, sends a pulse at priority 21 that makes thread 2 READY, and waits on a semaphore; thread 2 stays READY at 21 while the two loops at 22 run on CPU 0 and CPU 1, runs when they end, handles the disk interrupt and posts the same semaphore address; the request thread replies and dd is READY again. In the controls thread 2 runs as soon as it is ready; with `priority=25` the pulses carry priority 25 and thread 2 runs above the loops.

Trace Studio's latency gate catches the regression in 3 of 3 and passes both fixes in 3 of 3 each. Its inversion analysis names no cause: it shows the request thread blocked on a semaphore and does not follow the pulse and the semaphore to thread 2. The trace holds that step; the analysis does not make it.

io-sock, with the same loops and `on -p 30 ping -c 3 <host>` in place of dd (3 captures each way): every ping was answered, the loops at 22 did not hold ping up, and its requests to io-sock stayed short in all six captures. There was no wait for the analysis to explain.

## Afternoon results (`235ee70`)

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
| `TS_REQUIRE_ALL=1 venv/bin/python -m pytest tests -q` | 0 | 132 passed, 0 failed, 0 skipped |
| `TS_REQUIRE_ALL=1 venv/bin/python tests/test_tracestudio.py` | 0 | 132 `ok` |

## The CI script, twice

`tools/ci_qemu_check.sh prio_fixed --deadline hi@ts_psrv=5000 --no-inversions --client ts_pload/`, each time with its own fresh target and capture:

| Run | Exit | Lines |
|---|---|---|
| afternoon, `235ee70` | 1 | PASS trace integrity (679 of 690); FAIL deadline (20 of 20); FAIL inversions (20 suspected, 119 checked, 1 with insufficient evidence: `ts_pload/tid1 -> procnto`, a request handed off between two of procnto's threads); `check: 3 assertions, 2 failed`; JUnit 3 tests, 2 failures |
| evening, `15ebeb3` | 1 | PASS trace integrity (678 of 691); FAIL deadline (20 of 20); FAIL inversions (20 suspected, 119 checked, 0 with insufficient evidence); `check: 3 assertions, 2 failed` |

The target was stopped at the end of both runs.

## Codelab walk (afternoon)

codelab/find-priority-inversion.md as it is at `235ee70`, every block in order, in a fresh lab directory on a fresh target. The 3 "Check:" lines held:

| Check | Seen |
|---|---|
| `uname -a` on the target | the same line as the codelab's sample |
| `tracestudio info fixed.kev` | wide mode, no losses, 0 dropped events, the tracelogger line present; 21,499 events, 684 exchanges, 676 trustworthy |
| Clean up | the lab directory gone; no QEMU process left |

Along the way: `analyze` named 20 of 20 requests to ts_psrv over the deadline and 20 suspected inversions on the fixed-priority channel; `diff` of the fixed and the inheriting capture showed 20 of 20 to 0 of 20 and 20 inversions to 0; `check` exited 1 on the fixed capture and 0 on the inheriting one. The fast-mode aside gave 20 with insufficient evidence, as the codelab says it does. The Perfetto steps were checked on the converted trace with TraceProcessor.

## Deviations

- The codelab's lab directory and target had names of their own; the host-key question at the first `ssh` was answered yes.
- Seeded set: round 3's `pool_long_fixed` taken twice, as above.
- devb-eide: two earlier sets are not counted. In the first, the capture script ran at priority 10, so the loops kept it from starting dd until they ended. In the second, each capture read a new offset with no reboot between captures; its gate results were the same.
