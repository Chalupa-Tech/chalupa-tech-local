# OpenBao replicas get a node-pinned PriorityClass

**Date:** 2026-11-30
**PR:** https://github.com/Chalupa-Tech/chalupa-tech-local/pull/500

## What happened

From 2026-11-29 19:00 UTC every hourly VolSync run for
`openbao/data-openbao-0` failed with `Synchronizing=False, Node "" not found`,
and no mover pod was created. The last restic snapshot was taken at 18:00 UTC.

- The ReplicationSource uses `copyMethod: Direct`, which runs the mover on the
  node where the source PVC is mounted. `openbao-0` had been Pending since
  about 18:37 UTC, so it had no node.
- `data-openbao-0` is a `local-path` PV, which can only be used on
  `talos-worker-1`. After the 18:37 reschedule, stateless pods (nzbget 4Gi,
  tdarr 1Gi, …) filled that node to 99% of allocatable memory requests before
  `openbao-0` came back. The scheduler then reported `1 Insufficient memory, 2
  node(s) didn't match PersistentVolume's node affinity`, while worker-2 and
  worker-3 sat at 9% and 15%.
- OpenBao kept serving on 2 of 3 Raft members, and the `openbao-snapshot`
  CronJob kept succeeding. The only things lost were the PVC-level restic
  backups, plus Raft fault tolerance (one more node loss would have broken
  quorum).

Mitigation: `kubectl -n media delete pod tdarr-…` (an NFS-backed pod, not
pinned to a node). tdarr moved to worker-2 and `openbao-0` scheduled
immediately.

## Change

- `local-path-provisioner` wrapper: new cluster-scoped PriorityClass
  `node-pinned-stateful` (value 100000, `PreemptLowerPriority`, not global
  default). A pod that a `local-path` PV pins to one node can now evict
  default-priority (0) pods there. The evicted pods are free to reschedule on
  another node.
- `openbao` wrapper: `server.priorityClassName: node-pinned-stateful`. The
  render test asserts it.

The class lives in the local-path-provisioner chart because that chart is what
creates the pinning. If the openbao app syncs before the class exists, the
StatefulSet controller retries pod creation until it does.

## Follow-ups

Other `local-path` stateful workloads can hit the same failure: arrs-pg (CNPG),
grafana, audiobookshelf, readmebook, vmsingle, and victoria-logs. Each can opt
in by setting its `priorityClassName`. Keep the class to node-pinned stateful
pods only. If everything gets it, it stops working.
