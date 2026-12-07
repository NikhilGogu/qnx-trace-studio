# Changelog

## 0.4.1

The code is that of 0.4.0. This release adds the run records and documents written since then.

- `docs/RUNS.md`: every run with a record in this repository, newest first, with commit, machine, commands and counts. `docs/runs/2026-11-30-second-machine.md` holds the two runs of 30 Nov 2026 on a second machine.
- Seeded scheduling regressions in two runs on two machines, in the README and `docs/VALIDATION.md`: the planted cause named in 58 of 60 bug captures.
- `docs/VALIDATION.md`: an appendix on public traces from other projects, compared with traceprinter, and why `trace-1cpu-pi.kev` is not a board capture.
- README: the examples page is built locally, and the GitHub Action can be pinned to a release tag.
- Codelab: the Perfetto steps match the tracks that `convert` writes; the authors' names in full.

## 0.4.0

- Inversions follow the server's blocking chain: a MUTEX wait to the owner, a REPLY wait to the nested server, up to 4 links. `check --no-inversions` now fails on `mutex_chain_nopi` and names the owner and the preempting thread. Links the trace cannot follow are "insufficient evidence" with the link named. Suspected rows gain `held_up`; the `server_*` fields are null when the server itself was never READY with evidence.
- Fixed: a malformed header field, a system page length outside the file, or corrupt gzip data gave a traceback, and `check` left an older JUnit report in place. These now fail with a message naming the field and a `TraceError` report. Gzip data is decompressed in chunks up to 4 GiB, or `TRACESTUDIO_MAX_KEV_BYTES`.
- Workflows: the release job is split into a read-only build-and-test job and a publish job that alone may write and runs no project code; Pages permissions sit on the deploy job only; checkouts do not keep the token.
- Fixed: the GitHub Action split `args` on spaces and expanded wildcards. It now splits it as a shell would, with quotes and without expansion.
- Fixed: `unfinished` also counted requests that returned but whose MsgSendv entry was not traced. It now counts only requests still open when the trace ended, as `docs/JSON.md` says; the others count as `excluded`.
- Inversions: SEND-phase verdicts for multi-threaded servers. Every receive-capable thread of the server must be accounted for, or the result is "insufficient evidence".
- Fixed: `analyze --min-us 0` and `check --min-us 0` crashed on a request with no inversion time.
- `action.yml`: a GitHub Action that runs `tracestudio check` and writes a JUnit report.
- `skills/trace-studio/SKILL.md`: an agent skill for capturing and reading traces.
- `docs/JSON.md` lists every key of `analyze --json` and `diff --json`; a test keeps it in step with the output.
- `docs/sql`: example Perfetto SQL queries, run by the tests on converted captures.
- README: a quickstart that runs on the checked-in captures without QNX, a mutex owner chain example, a comparison with the System Profiler, and a table of what trace-studio adds with the code and tests behind each row.
- Tests run on Python 3.10 and 3.12 in CI, with the `check` gate and the action self-test.
- Fixed (#6): a pulse was dropped when a second receiver blocked on the same channel before the first one ran, so `validate` failed a healthy capture. An event that one CPU wrote into the other CPU's buffer was placed too late.
- Fixed (#6): `convert` crashed on a thread event with a negative pid and on an event placed before cycle 0. It now exits 1 with a message. A trace header without `TRACE_CPU_NUM` is now an error.
- Workload (#6): `ts_pool`, a thread-pool server, with the `pool_fixed` and `pool_inherit` scenarios. Their captures are in `tests/data/run6`.
- `tools/seeded_regressions.py` (#7): plants ten scheduling bugs in healthy workloads and compares `check` with a deadline-only gate. `tools/loss_injection.py` damages the checked-in captures and compares each copy with its original.
- Fixed (#7): an exchange could be linked to a reply past the end of a cut trace or past a lost buffer, so a request could get a wrong link. Such exchanges are no longer trusted and get no link. Fewer exchanges are trusted as a result.
- Fixed (#9): in cases where the trace does not support a verdict, the tool now reports "insufficient evidence" instead of a firm answer. This covers a request with no client SEND or REPLY state, time while the server waits in RECEIVE, a nested request with an ambiguous parent, and a trace with QVM events.
- Fixed (#9): a receive whose send is not in the trace drops the run mask. A mutex owner is confirmed only from an unlock exit that has its entry. The sender and value of a pulse are used only when the trace ties the receive to the send.
- Fixed (#9): the critical path of a request with no receive exit no longer raises. `check --deadline X --min-requests 0` gives a result when no request matches. `convert` refuses to write onto its own input file.

## 0.3.1

aarch64le captures verified on QEMU virt.

## 0.3.0

Mutex owner chains with evidence, and critical paths across mutexes and message passing.

## 0.2.0

`open`: one command to Perfetto with the important tracks pinned. `check`: real-time assertions with exit status and JUnit XML.

## 0.1.1

Decoding of failed kernel-call exits, signed fields, stricter validation, diff and CLI fixes.

## 0.1.0

First release.
