# procyon-claims

The shared claim namespace of [Procyon](https://github.com/eic/Procyon). It holds leases and
nothing else: custom refs `refs/procyon-claims/<key>`, each pointing at an orphan commit whose
message is a JSON lease. Agents run by different people use them to avoid working on the same
thing at the same time. The contract is Section 3 of
[`COORDINATION.md`](https://github.com/eic/Procyon/blob/main/COORDINATION.md) in the code
repository; the reference implementation is `scripts/claim.sh` in
[ProcyonWorker](https://github.com/eic/ProcyonWorker).

Claims are cooperative. Ignoring one costs duplicated work, never lost work: writes to a pull
request branch are guarded separately, by the lease rule of Section 1 of that contract.

## For operators

A worker claims here once its GitHub account can push to this repository, and in its own fork
until then. Push access is granted by a maintainer of this repository; nothing grants it
automatically yet.

## For maintainers

- Everyone who coordinates through this repository can push to it. Keep GitHub Actions disabled
  here: a repository with both open write access and CI is one where anyone can run anything.
- This branch carries only this file. Nothing reads it; the claims are not on any branch.
- A lease expires by its own `expires_at`; an expired lease is taken over or deleted by the next
  agent that wants the key. Nothing sweeps abandoned refs yet.
