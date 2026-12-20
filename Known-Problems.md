# Known problems

268 problems are on record; 3 are not fully fixed. Details: [Probleme.md](https://github.com/leon1706-lol/Aether-Vault/blob/master/development/Probleme.md).

## Not fully fixed

- **#214** `server-tests-windows` still hangs at exit on some runs, after every test passed — 🔴 `closed` (v1.10.0), environmental: not reproducible, guarded by the watchdog
- **#151** `test_perf_gate.py`'s `log()` probe fails even at 8x its budget on this dev box — proven to be this machine's raw file-I/O latency, not an av_cli regression — 🔴 `closed` (2026-09-11), environmental, not a code issue
- **#149** `tests/test_daemon.py`'s full 53-test file never prints its own pytest summary line on this dev box (environmental, not a code bug) — 🟢 superseded by #152 (this diagnosis was wrong)

## Recent

- **#288** A saved stylesheet could meet the new website — 🟢 `fixed` (2026-12-20)
- **#287** The app header kept the old vault or branch — 🟢 `fixed` (2026-12-20)
- **#286** The website had no navigation on phones — 🟢 `fixed` (2026-12-20)
- **#285** The app could not create a repository in AV Main — 🟢 `fixed` (2026-12-20)
- **#284** The release install check ran an AV Main command on AV Lite — 🟢 `fixed` (2026-12-20)
- **#283** Browsers kept showing the old logo after it changed — 🟢 `fixed` (2026-12-20)
- **#282** A resumed `av test --lowmem` shrank the README test counts — 🟢 `fixed` (2026-12-20)
- **#281** `av init` crashed where a prompt could not be drawn — 🟢 `fixed` (2026-12-20)
- **#280** The registry token in `.av/config` was readable by other users — 🟢 `fixed` (2026-12-20)
- **#279** The native `commit` left no line in the action log — 🟢 `fixed` (2026-12-20)
- **#278** A merge step or a file/folder swap could destroy or half-switch files — 🟢 `fixed` (2026-12-19)
- **#277** `merge`, `rm` and `stash` could destroy uncommitted text — 🟢 `fixed` (2026-12-19)
- **#276** A repository folder from someone else could write outside itself or run code — 🟢 `fixed` (2026-12-19)
- **#275** The website's Docker Hub pull command named a missing repository — 🟢 `fixed` (2026-12-19)
- **#274** `av clone` with a folder silently contacted localhost — 🟢 `fixed` (2026-12-19)
