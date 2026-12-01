# Validation evidence

The measurements were made on the build box (Ubuntu 22.04, QNX SDP 8.0) against 20 captures from the QEMU targets described in the README: 17 x86_64 (runs 1 to 4) and 3 aarch64le (run 5). The first 14 x86_64 captures (runs 1 to 3) were the set of v0.1.1; run 4 added the mutex captures.

Eleven of the 20 are in the repository. Run 6 adds the two thread-pool captures (`workload/ts_pool.c`), taken later on an x86_64 QEMU target built by `mkqnximage` (QNX 8.0, 2 CPUs). `tests/data/run6` contains QNX captures of the fixed-priority and inheritance-enabled thread-pool scenarios. Synthetic tests cover additional cases. The test suite runs on these 13:

| directory | captures | target |
|---|---|---|
| `tests/data/run1` | `ipc_fast`, `ipc_wide`, `prio_fixed`, `prio_inherit` | x86_64 |
| `tests/data/run3` | `cancel`, `prio_fixed_rx`, `prio_inherit_rx`, `rm_small` | x86_64 |
| `tests/data/run4` | `mutex_chain_hog`, `mutex_chain_nopi` | x86_64 |
| `tests/data/run5` | `prio_fixed` | aarch64le |
| `tests/data/run6` | `pool_fixed`, `pool_inherit` | x86_64 |

The other nine (seven x86_64, among them the run 2 captures, `rm_traffic` and `mutex_chain`, and two aarch64le) stayed on the build box. The totals below that include them cannot be reproduced from the repository alone.

To check the 13 checked-in captures yourself on a host with the QNX SDP:

```
source ~/qnx800/qnxsdp-env.sh            # puts traceprinter on PATH
python3 tools/validate_all.py tests/data --out validation-summary.txt
```

It runs `traceprinter` and `tools/compare_traceprinter.py` on every capture, and `tracestudio validate` on every capture that has workload logs, and prints one PASS or FAIL line per check with its counts. Without the SDP, `--skip-traceprinter` runs only the validate checks.

- Parser against `traceprinter` on the 13 checked-in captures (`tools/validate_all.py tests/data`, rerun on 18 Nov 2026 with SDP 8.0): 369,402 events identical, 1,097,066 argument values compared, 0 mismatches; every logged request of the 11 captures with workload logs matched. This is the count anyone can reproduce from the repository.
- Parser against `traceprinter` (`tools/compare_traceprinter.py`, exact values), 17 build-box captures (log on the build box, not reproducible from the repository): 739,841 events identical in timestamp, CPU, class and event; 2,428,184 argument values compared, 0 mismatches, sign included. They are the arguments of 70 event kinds (235 event and field pairs): thread states (pid, tid, priority, policy), process creation, destruction and names, PATHMGR and TIMER system events, interrupts, CONTROL/TIME, the COMM events, the entries and exits of MsgSendv, MsgSendvnc, MsgReceivev, MsgReceivePulsev, MsgReplyv, MsgError, MsgSendPulse, ChannelCreate, ConnectAttach, ConnectDetach, ThreadCtl, ThreadCtlExt, SchedSet, SyncMutexLock, SyncMutexUnlock and SyncTypeCreate, and the return code and errno of every failed kernel call. Not compared: 388,758 values of 304 kinds that traceprinter prints and trace-studio does not decode (the arguments of the other kernel calls, such as the other SYNC_*, TIMER_* and CONNECT_*_INFO calls and MsgReadv/MsgWritev, `_msg_info` fields it skips, and MMAP events; 69,108 of these events have no decoded argument at all), and 9,085 decoded values traceprinter does not print in a comparable form (CONTROL/BUFFER counts, MsgSendvnc exit status, COMM SIGNAL, a few message words). The largest capture (`rm_traffic`, 12.4 MB) has 306,436 events. The layouts of failed exits, INT_CALL, the signed 64-bit counts, MsgSendPulsePtr and the mutex calls were also checked against traceprinter on a synthetic trace (a unit test does this when traceprinter is installed).
- aarch64le (QEMU virt under TCG, 2 CPUs; 3 captures): 158,352 events identical to traceprinter and 487,334 argument values compared, 0 mismatches; 280 of 280 logged requests matched (200 in `ipc_wide` with 4 of 4 client pulses and 425 of 425 timer pulses, 40 in each `prio_*`); `prio_fixed` has 20 suspected inversions (SEND-blocked, run mask 0x1, hog at 20 on CPU 0) and 20 of 20 deadline misses at 5 ms, `prio_inherit` none and 0 of 20; `tracestudio check --deadline hi@ts_psrv=5000 --no-inversions --client ts_pload/` exits 1 and 0; TraceProcessor imports all three without errors.
- Message linking against the workload's own logs (`tracestudio validate`): 1,100 of 1,100 logged requests matched to the right client thread, server thread, rcvid, coid and MsgSend outcome (480 in run 1, 480 in run 2, 80 in run 3, 60 in the mutex captures), every SEND and DONE record paired, including all 160 forwarded requests of runs 1 and 2 linked to their parent, with rcvids reused up to 186 times; the pulse counts of the 4 `ipc_*` captures agree with the logs. Mutexes: all 60 of mrx's waits in the three mutex captures match the logs (mutex address, owner thread, owner value as the holder's TLS `__owner`, release between the holder's UNLOCK and mrx's ACQUIRED logs, and the holder's decoded request to ts_mslow).
- Inversions: 20 of 20 hi requests flagged with a fixed-priority channel and 0 with inheritance, both when the hog strikes before the receive (`prio_fixed`, SEND-blocked) and after it (`prio_fixed_rx`, REPLY-blocked); 0 in the wide-mode IPC capture. Requests that procnto received on one thread and replied to on another are reported as insufficient evidence: 2 in `prio_fixed`, 2 in `prio_inherit`, 1 in `prio_inherit_rx`, 8 in `ipc_wide`. Fast mode records no priorities, so `ipc_fast` has no inversions and 31 requests with insufficient evidence. Deadline misses at 5 ms: 20/20 versus 0/20 in both pairs.
- Cancellation (`cancel`, checked by the regression test `test_cancellation_matches_the_workload_log`; validate does not cover this workload): all 15 logged sends decoded with the logged outcome (5 replied, 10 cancelled with return code -1 and the logged errno, ETIMEDOUT or EINTR), and the 10 late MsgReply calls that failed in the log are exactly the 10 replies the decoder could not attach to any exchange.
- Resource managers: summing the bytes of `cat`'s `_IO_READ` replies per candidate path gives 26 paths in `rm_traffic`: 25 equal the file size (`wc -c` on the target) and `librcheck.so.1` has twice its size, because `cat` also read it through the symlink `librcheck.so`; both files in `rm_small` match. In `rm_traffic` 7,293 `_IO_*` names are candidates (servers other than procnto), and 90 messages with an `_IO_*` number on connections with no `_IO_CONNECT` evidence are left unnamed.
- Fault injection (`tools/drop_buffer.py`): removing 4 of the 15 kernel buffers inside the workload window of `ipc_wide` leaves 108 of 200 requests matched, 62 without a candidate, no wrong link in that test (server, rcvid, coid, request id, parent); 2 outcomes contradict the log, both on exchanges flagged untrustworthy, and the pulse counts differ, so validation fails.
- Perfetto import: on the build box, TraceProcessor 0.59.1 loaded the 14 x86_64 captures of runs 1 to 3 (v0.1.1) and the 3 aarch64le captures with no error or data-loss stats; every flow joins slices of one transaction; no slice has a negative duration. The test suite repeats these checks on all 13 checked-in captures (`test_every_checked_in_capture_converts_and_loads`).
- Tests: `python3 tests/test_tracestudio.py` (or pytest) runs 132 tests: 83 on synthetic slot streams (one checks that gzip-compressed traces read like plain ones), including a counterexample for each defect found in code review (among them: deleted middle slots, a partial final slot, losses at trace start, unanchored timestamps, READY inside a loss window, untraced and supplied run masks, inheriting channels, stale channel identities after a loss, other possible receivers, reused thread ids, sporadic scheduling, clipped attribution, untrustworthy children, receive attribution, cross-thread replies, stale replies, ambiguous parents, wakeups across a re-block, pulse queues out of sync, candidate paths and names, untrustworthy exchanges without arrows, failed kernel-call exits, INT_CALL, signed 64-bit and `_msg_info` fields, MsgSendPulsePtr, unpaired and shared log records, wrong coid, outcome and pulse counts, diff rows without samples and changed priority shares, non-finite or negative numbers, a zero inversion threshold, a request whose start is not traced counted as excluded and not unfinished, inversions through a mutex owner (owner known, unknown, at the link limit, at the client's priority), unreadable input and short CSV records, malformed header fields, system page lengths and gzip data, an event placed before cycle 0, an event of another CPU inside a buffer, `open`'s page, protocol, Host, token and Origin checks and private cache, `check` on lost events, empty assertions, inversion coverage, server-scoped deadlines and JUnit edge cases), and 30 on the captures in `tests/data` (including the README quickstart commands, the JSON keys documented in `docs/JSON.md`, the commands in the agent skill, the GitHub Action's split of `args`, the example SQL in `docs/sql`, the examples page with times withheld, the links and test counts in the docs, `tools/validate_all.py` without traceprinter, the two thread-pool captures in `tests/data/run6`, the code and tests named in the README's capability table, the conversion and TraceProcessor load of every one of them, `--min-us 0` from the command line, the two mutex captures with a tampered-log counterexample, an aarch64le capture, CLI exit codes, `check` on `prio_fixed` and `prio_inherit` with their JUnit reports, `check` failing on `mutex_chain_nopi` and passing on `mutex_chain_hog` through the mutex chain, `open`'s cache and default pins, loss injection on two captures, and four cut copies whose missing tail must not give an exchange a later exit). The other 19 are in `tests/test_freeze_fixes.py`: one or more counterexamples for each defect fixed after review of the analyses, the model, the export and the CLI. With `TS_REQUIRE_ALL=1` a missing `traceprinter` or perfetto package fails the run. The count depends on the version. v0.3.1 had 82 tests, and they passed that way on the build box. The suite had 113 tests on 18 Nov 2026 (83 + 30, before `tests/test_freeze_fixes.py` existed), and all 113 passed with `TS_REQUIRE_ALL=1` on an x86_64 Linux host with the SDP. v0.4.0 has 132 tests: those 113 and the 19 of `tests/test_freeze_fixes.py`, added on 25 Nov 2026. The four thread-pool tests added after v0.3.1 run in CI.
- Packaging: a wheel and an sdist built with `python -m build` install in fresh venvs and run on Python 3.10 (build box) and 3.12 (development host). The sdist carries the test files but not `tests/kevgen.py` or the fixtures; run the tests from the repository.

## Seeded scheduling regressions (QNX target)

`tools/seeded_regressions.py` plants one scheduling bug in a healthy workload and asks two gates about it. Ten bugs: priority inheritance off on a channel (`prio_fixed`, `prio_fixed_rx`, `pool_fixed`, `pool_long_fixed`, and the nested server's channel in `mutex_chain_slowfixed`), a `PTHREAD_PRIO_NONE` mutex (`mutex_chain_nopi`), a receiver's run mask narrowed to one CPU (`pool_narrow`), the hog raised above the client (`prio_hog_high`), the client lowered below the hog (`prio_hi_low`) and a thread pool cut to one receiver (`pool_long_one`). Each bug has a healthy parent among seven controls (`prio_inherit`, `prio_inherit_rx`, `prio_inherit_late`, `mutex_chain_hog`, `pool_inherit`, `pool_wide`, `pool_long`). All 17 are scenarios of `workload/run_scenarios.sh`. The expected cause of each bug is written in the script before any capture is scored.

The baseline is a deadline-only gate: tracelogger writes the trace, traceprinter decodes it, and the workload's own per-request log says whether hi missed its deadline. trace-studio runs `check --deadline ... --no-inversions --client ...` and names a cause for every late request: a suspected inversion with its preemptor and blocked server thread, or else the longest kind of the request's critical path and the thread that held the CPU.

Run on 18 Nov 2026: one x86_64 QEMU target built by `mkqnximage` (QNX 8.0.0, 2 CPUs), three rounds of all 17 scenarios, 51 captures. The seeded comparison used x86_64 QNX guests only. The repository also includes an aarch64le QEMU capture. No physical board is claimed.

| | baseline | trace-studio |
|---|---|---|
| bug captures where the gate fails (of 30) | 30 | 30 |
| bug captures with a cause named (of 30) | 0 | 30 |
| bug captures with the expected cause (of 30) | 0 | 30 (10 of 10 bugs, every round) |
| wrong cause / insufficient evidence | none named | 0 / 0 |
| control captures where the gate fails (of 21) | 0 | 1 |

The one failing control is `mutex_chain_hog` in round 1: 0 suspected inversions and no late request, but one request from hi to procnto had insufficient evidence (procnto received it on one thread and replied on another), and the gate allowed none. The other two rounds of that control pass.

## Loss injection (host only)

`tools/loss_injection.py` damages the 13 checked-in captures and compares what trace-studio says about each damaged copy with what it says about the original: links of every exchange it still calls trustworthy (server thread, rcvid, coid, replier, status, timestamps, parent and nested requests), suspected inversions, mutex owners, `validate` against the workload logs, and whether `check` fails its trace integrity assertion when loss is reported. A missing parent link is counted apart when the parent itself is no longer trusted.

Each of the 13 captures gets 10 seeds of each of ten damage kinds. Six kinds leave a mark the decoder can see: whole buffers dropped, slots dropped, a kernel "dropped events" record, the file cut inside a slot or inside a buffer, and two buffers of one CPU swapped. Four cannot be seen in principle, because the result is a valid trace of a shorter or reordered run: the last one to three buffers of the file dropped, the file cut at a buffer boundary, buffers of different CPUs interleaved in another order (each CPU's own order kept), and short runs of plain events shuffled inside a buffer. Copies where a kind does not apply are skipped.

Run on 18 Nov 2026 (`python3 tools/loss_injection.py tests/data --seeds 10 --json ...`), same seeds before and after the end-of-trace fix described below:

| | detectable damage | undetectable damage |
|---|---|---|
| damaged copies (skipped) | 780 (0) | 423 (97) |
| copies where loss is reported | 780 | 0 |
| copies where `check` passes although loss is reported | 0 | 0 |
| exchanges still called trustworthy, before / after | 503,832 / 502,678 | 293,129 / 290,739 |
| wrong links among them, before / after | 84 / 0 | 60 / 0 |
| suspected inversions: wrong / missed (after) | 0 of 2,026 / 0 | 0 of 2,584 / 0 |
| mutex owners named: wrong | 0 of 2,945 | 0 of 1,626 |
| `validate` WRONG lines / crashes | 0 / 0 | 0 / 0 |

Before the fix, 144 wrong links in 71 copies. Under detectable damage: 23 wrong parents where the parent is still trusted, 33 parents that point at a request that is itself untrusted, 16 wrong nested requests and 12 wrong fields (server, rcvid, replier or exit time). Under undetectable damage: 59 wrong fields and 1 wrong nested request, all from drop_tail and truncate_at_buffer. Verdicts held before the fix too: no wrong or missed inversion, no wrong mutex owner, no WRONG from `validate`, and `check` failed on every copy with reported loss.

Three causes, each fixed in `tracestudio/kev.py` and `tracestudio/model.py`:

- End of the trace. When one CPU's stream stops before another's, a later exit on the other CPU was attached to an exchange still open. Now, when a file may be cut (a CPU's last buffer is full, or a loss lasts to the end), an exchange that ends after the last event of any CPU is untrusted.
- Stale parent. A request held by the sender while events were lost may have been answered unseen. Its nested requests now get no parent; the candidates are recorded.
- Unseen receive. A reply to a request whose receive was lost means some thread of that process held it. Parent links of requests sent by that process between the first loss and the reply are dropped.

The cost is coverage, not correctness: 3,544 fewer exchanges are trusted (of 796,961), 866 parent links are left unset where the parent is still trusted (69 before), and 4,610 inversions are suspected (4,658 before). On the 13 checked-in captures no output changes, and the 51 seeded captures give the same table.

`tests/test_tracestudio.py` runs the six detectable kinds on two captures with one seed each and asserts the verdict counts above are 0. It counts links but does not assert them.

### Corrupted copies that still pass `check`

Forty corrupted copies of `run1/prio_inherit` (random bytes, random 4 KiB blocks, cuts, header bytes): 12 still pass `check`, none with reported loss. Ten give the same hi requests and no trusted exchange that the original lacks (four changed one header byte). Two do not: `bytes25` (198 random bytes changed) has 6 trusted exchanges with a wrong server, rcvid or coid, and `block37` (one 4 KiB block overwritten) loses one hi request. A `.kev` file has no checksum, so random byte damage inside a valid slot cannot be told from real data.

## Appendix: traces from other public projects

On 30 Nov 2026 we read 137 QNX kernel trace files that 21 other projects publish in their own public repositories. This appendix lists two sets from them: every capture whose header names a board, and every capture that its authors describe as free of priority inversion. None of these files is copied into this repository. Each row gives the repository, the commit we read, the path and the SHA-256 of the file, so that anyone can fetch the same file and check it. The commits:

| Repository | Commit |
|---|---|
| [adityareddy-dev/qnx-deadline-debugger](https://github.com/adityareddy-dev/qnx-deadline-debugger) | `2aba5cfec8c91e2820378d87d3bac5eff3d587f4` |
| [Aschenbath/kevscope](https://github.com/Aschenbath/kevscope) | `a64024ef7d6f823a08df723eb1e6a017caf547b7` |
| [aumerrr/qnx_med](https://github.com/aumerrr/qnx_med) | `7afc4a06eb469edbc7f2490164255a70fd5716e1` |
| [chinesepowered/hack-qnx-latencylens](https://github.com/chinesepowered/hack-qnx-latencylens) | `d55afe5cc19af3ac7f6f9b0a02483de5af5d0215` |
| [jajanb923-netizen/qnx-trace-lens](https://github.com/jajanb923-netizen/qnx-trace-lens) | `e3906f1faf866e257de389c8a4a04b837f3da968` |
| [Marc-Dvci/rmw_qnx](https://github.com/Marc-Dvci/rmw_qnx) | `ef782629137fc2d2c0ab6d734c8e96555c03747d` |
| [mevlanayalcin/qtraceguard-qnx8](https://github.com/mevlanayalcin/qtraceguard-qnx8) | `1b54adbbf523754937b02d4f025a3fac6d55c96a` |
| [ml13c/resiliencelab](https://github.com/ml13c/resiliencelab) | `3cf3eac24decf3e09655b29c4c0de47fadbd4fc2` |
| [vychopade/qbridge](https://github.com/vychopade/qbridge) | `d1c401e1d3a8ee76801c1f30f2103ee2a71d2366` |

### Captures from Raspberry Pi boards, compared with traceprinter

Nine captures from two other projects whose trace headers name QNX 8.0.0 on a Raspberry Pi 4B (one) or a Raspberry Pi 5 (eight), compared with the SDP 8.0 `traceprinter` by `tools/validate_all.py` at commit `15ebeb3` (the parser and the model are the same on main). Every event was identical in timestamp, CPU, class and event, and every compared argument value matched.

| Repository | Path | SHA-256 | Board | Events identical | Argument values compared | Mismatches |
|---|---|---|---|---|---|---|
| aumerrr/qnx_med | `qnx_med_multicore_processing/qnx_med_multicore_processing/results/trace.kev` | `5cd8c69b80bdfcc031ec8e0287f0bb7490e706aa218e2f9cc35705ee74ec3eeb` | Raspberry Pi 4B | 2,504,353 | 4,298,763 | 0 |
| ml13c/resiliencelab | `traces/2026-11-10-killcheck/probe.kev` | `5c4ccdda599471513bcd5f18496969b697e12d79bdf3e878714f86dbf245ebd0` | Raspberry Pi 5 | 193,339 | 556,969 | 0 |
| ml13c/resiliencelab | `traces/2026-11-14-demo-precise/baseline.kev.gz` | `4ea6e6d69cebdad0d1b0367e195f26e5225d075deec8adfca5838a7cc028b0c1` | Raspberry Pi 5 | 229,806 | 654,940 | 0 |
| ml13c/resiliencelab | `traces/2026-11-14-demo-precise/control_fifo.kev.gz` | `91a8d37f0bc3ea83e48200f94e743cb60f20eb2df441e7d27974a5d11c1f3e40` | Raspberry Pi 5 | 211,958 | 614,841 | 0 |
| ml13c/resiliencelab | `traces/2026-11-14-demo-precise/control_rr.kev.gz` | `754ea9f96f9bce585f78d6284bc71f40356d043248be7c7bbd1c5fbd38839ae0` | Raspberry Pi 5 | 203,383 | 601,054 | 0 |
| ml13c/resiliencelab | `traces/2026-11-14-demo-precise/defect.kev.gz` | `e55ca463535ab756371fc4ef744c99932018cdd5ef18ea9aa12abbac5418aae6` | Raspberry Pi 5 | 218,185 | 645,518 | 0 |
| ml13c/resiliencelab | `traces/2026-11-14-demo-precise/defect_cpu0.kev.gz` | `a4fcb2b8c82a8e9905fc2925725d6c6ca46ec978397c8227f497b7e05a87cbb1` | Raspberry Pi 5 | 212,826 | 613,685 | 0 |
| ml13c/resiliencelab | `traces/2026-11-14-demo-precise/fixed.kev.gz` | `d4349fe6d4eeefb98322001fa9b0c5337601f13e46549ed3360920cae6059096` | Raspberry Pi 5 | 213,272 | 632,345 | 0 |
| ml13c/resiliencelab | `traces/2026-11-14-demo-precise/fixed_direct.kev.gz` | `e2c197612553df46e8413d8cf66a1e3457fcc813c8cc12d24891edbba30b5fd5` | Raspberry Pi 5 | 200,884 | 594,098 | 0 |
| **9 captures** | | | | **4,188,006** | **9,212,213** | **0** |

To repeat it, fetch each file at its commit (`https://raw.githubusercontent.com/<repository>/<commit>/<path>`), check it with `sha256sum`, put the nine files in one folder, and run on a host with the QNX SDP:

```
source ~/qnx800/qnxsdp-env.sh
python3 tools/validate_all.py <folder> --out board-summary.txt
```

### Captures whose authors state that there is no inversion

17 captures in 7 repositories are described by their authors as healthy or fixed, with no priority inversion. `tracestudio analyze` with its defaults, at commit `15ebeb3`, named a suspected inversion in none of them. In 7 of them it reported requests with insufficient evidence, each with its reason.

In `traces-real/trace-1cpu-pi.kev`, "pi" stands for priority inheritance, as that project's README says; its pair without inheritance is `trace-1cpu-nopi.kev`. The header of that capture names QNX 8.0.0 on x86pc, so it is not one of the board captures above.

| Repository | Path | SHA-256 | Where the authors say so | Suspected inversions | Requests with insufficient evidence |
|---|---|---|---|---|---|
| adityareddy-dev/qnx-deadline-debugger | `captures/fixed.kev` | `fc713f1004b565ca64206f5c06553a9a48e3733ec60e223050a30a76e60b09d4` | README | 0 | 0 |
| adityareddy-dev/qnx-deadline-debugger | `captures/repeat/fixed.kev` | `0d9b7c007711f5b945f4e70aa69097f04bcacc2e276a3cad150a3c9a98f90781` | README | 0 | 0 |
| Aschenbath/kevscope | `tests/data/inherit.kev` | `5bb1c3f0b68fcfe016cebb7eeaeb4bc2ca3e1b01f5256541fcad898dd0f7056e` | README | 0 | 0 |
| Aschenbath/kevscope | `tests/data/ipc-inherit.kev` | `4160bb3c3b78ed3b7d6053c2380b74dbf92c93304e6a149081fa68bcaf3233d6` | README | 0 | 0 |
| Aschenbath/kevscope | `tests/data/mutex-inherit.kev` | `cdd2bbdb197e526beab7ef450902c73216d5bd2db6b31ca08c774458e7b7e62e` | README | 0 | 0 |
| chinesepowered/hack-qnx-latencylens | `demo/traces/fixed.kev` | `de56cb73529758be4cabd6cdd347e2ff274dc90aa4c29dc835c6aefb379970b3` | README | 0 | 0 |
| chinesepowered/hack-qnx-latencylens | `samples/traces/baseline.kev` | `0cb4d7414a4c7e3068eb34a7e50ee468039c8c71d1b770744522e58059f1b6d3` | README | 0 | 11 |
| chinesepowered/hack-qnx-latencylens | `samples/traces/inversion-fixed.kev` | `5fc90df2ace5639db52b12fa5a72e0a486b3d676eb4103f44ae90a3dd8e6da3a` | README | 0 | 2 |
| jajanb923-netizen/qnx-trace-lens | `traces-real/trace-1cpu-pi.kev` | `ac4dd67ff1763fe884feb6f9407f7c225b0e7dae00f6b6f556b4ffc156faee10` | README | 0 | 1 |
| Marc-Dvci/rmw_qnx | `results/trace-ros2-20261107-053447/rmw_qnx.kev` | `92bd754ada1a15478dc0f723ff445bea6fb91f3fcf8f232875a5396f6bc2edcd` | README | 0 | 5 |
| Marc-Dvci/rmw_qnx | `results/trace-ros2-20261107-063419/rmw_qnx.kev` | `ef4bfe387fbd59872b22d5ae25068251d79cce08313f32befcd987e387848d81` | README | 0 | 3 |
| Marc-Dvci/rmw_qnx | `results/trace-ros2-20261107-080641/rmw_qnx.kev` | `8ac1c664bfd5b5c78019eed91e7f88cc2a5e8c3baa54aa40ee98b5e6326a60fc` | README | 0 | 3 |
| mevlanayalcin/qtraceguard-qnx8 | `samples/qnx8_live/qnx8_healthy.kev` | `d0bfa60a4c43bb5f1de2349ac8281b8528da318e4c30e9c63ba757c67ba44d01` | README | 0 | 4 |
| vychopade/qbridge | `examples/traces/msgpass_fixed.kev.gz` | `57e3a19e50ac793fb352053c14e52b9980af62345074b0df01bffae684d82acc` | README | 0 | 0 |
| vychopade/qbridge | `tests/fixtures/kev/condvar_fixed.kev.gz` | `dfc4da137824f80ae104db8eb71b89dd9e7c23abe02d25f937f49cf531af3ec8` | README | 0 | 0 |
| vychopade/qbridge | `tests/fixtures/kev/inversion_fixed.kev.gz` | `454948e416d43ed89cd3162138f943ed3dceea43d128d5f3d0511a66c8f81967` | README | 0 | 0 |
| vychopade/qbridge | `tests/fixtures/kev/msgpass_fixed.kev.gz` | `be308b1639b81997ab91b0a6f3da66f3f92f6ccd4d8c3e00d4548dc7c21e253f` | README | 0 | 0 |

To repeat it, fetch each file as above and run `tracestudio analyze <file>` on it. No QNX SDP is needed for this step.
