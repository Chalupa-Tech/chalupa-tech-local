# Clear stale TRaSH-Guides git lock in Clonarr's init container

**Date:** 2026-11-30
**PR:** [#502](https://github.com/Chalupa-Tech/chalupa-tech-local/pull/502)

## What

In `gitops/apps/media/clonarr/values.yaml`, the `ensure-sparse-checkout` init
container now removes `.git/index.lock` from the TRaSH-Guides clone before it
runs `git sparse-checkout set`.

## Why

Clonarr was stuck in `Init:CrashLoopBackOff` (303 restarts over ~25h).
The init container kept exiting with code 128:

```
fatal: Unable to create '/config/data/trash-guides/.git/index.lock': File exists.
```

A Clonarr pod was killed in the middle of a git operation, leaving a 0-byte
`index.lock` on the NFS share (`Configs/clonarr` on `media-plexmedia`). The
file's mtime is 2026-11-27 19:23 UTC. The share outlives the pod, so every new
pod hit the same lock, and the script's `set -eu` made it exit right away.

Deleting the lock is safe at this point. The deployment uses the `Recreate`
strategy and init containers run before the main container, so nothing else
can be running git against the clone.

## Remediation applied

I deleted the lock by hand with a one-off busybox pod that mounted the claim,
then deleted the Clonarr pod. The new pod came up 1/1 Running.
