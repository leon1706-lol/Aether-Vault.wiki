# Known problems

243 problems are on record; 2 are not fully fixed. Details: [Probleme.md](https://github.com/leon1706-lol/Aether-Vault/blob/master/development/Probleme.md).

## Not fully fixed

- **#214** `server-tests-windows` still hangs at exit on some runs, after every test passed — 🔴 `closed` (v1.10.0), environmental: not reproducible, guarded by the watchdog
- **#151** `test_perf_gate.py`'s `log()` probe fails even at 8x its budget on this dev box — proven to be this machine's raw file-I/O latency, not an av_cli regression — 🔴 `closed` (2026-09-11), environmental, not a code issue

## Recent

- **#243** `av restore` left `av status` reporting the restored file as modified — 🟢 `fixed` (v1.10.0)
- **#242** `av inspect` died on an empty OFF mesh instead of returning an envelope — 🟢 `fixed` (v1.10.0)
- **#241** Test-only: the shared registry client leaked between tests through two module aliases — 🟢 `fixed` (v1.10.0)
- **#240** The improver promotion gate ran only in the client — 🟢 `fixed` (v1.10.0)
- **#239** The agent action log was never written — 🟢 `fixed` (v1.10.0)
- **#238** A fresh Helm install hung on its own migration hook — 🟢 `fixed` (v1.10.0)
- **#237** Webhook secrets, backups and exports were stored or shipped unprotected — 🟢 `fixed` (v1.10.0)
- **#236** V1.9.1 CI: Windows suite cancelled, docs page and lock digests stale on Linux — 🟢 `fixed`
- **#235** Fuzz CI could not install `atheris` on Linux — 🟢 `fixed`
- **#234** `av prove --check-sorry` could never find an unfinished proof — 🟢 `fixed`
- **#233** `av show <annotated-tag>` printed `None` for tagger, date and message; `av webhooks delete` failed on a webhook with deliveries — 🟢 `fixed`
- **#232** Connection failures and error bodies leaked tracebacks from remote commands — 🟢 `fixed`
- **#231** SSO login routes were unreachable on a server that required a token — 🟢 `fixed`
- **#230** A SAML RelayState could send the session token to another site — 🟢 `fixed`
- **#229** Thirty known vulnerabilities in dependencies — 🟢 `fixed`
