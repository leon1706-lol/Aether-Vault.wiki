# FAQ

**What is AV Lite?**
The local-first edition: versioning on your own computer, with no server or account (`pip install aether-vault-lite`).

**Is it free?**
Free for noncommercial use under PolyForm Noncommercial 1.0.0; commercial use needs a license.

**Does it work offline?**
Yes. Commits are local; pushes are queued in `.av/pending_push` and drained by `av push`.

**Does my data leave my machine?**
Not with AV Lite unless you add a remote. A remote is a registry you run or one you sign up for; there is no telemetry.

**Which systems does it run on?**
Windows, macOS and Linux, Python 3.10 to 3.14.

**I found a bug.**
Open an issue on GitHub; fixed and open problems are listed on [Known-Problems](Known-Problems).
