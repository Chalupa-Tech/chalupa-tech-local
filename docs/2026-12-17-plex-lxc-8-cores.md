# Plex LXC: 8 cores, and make the core count converge

**Date:** 2026-12-17

**PR:** https://github.com/Chalupa-Tech/chalupa-tech-local/pull/505
(fix: https://github.com/Chalupa-Tech/chalupa-tech-local/pull/506)

## What

- `plex_lxc_cores` 6 → 8 in `ansible/roles/plex_lxc/defaults/main.yml`.
- New task in `ansible/roles/plex_lxc/tasks/main.yml`, "Ensure CPU core count
  matches configured value": runs `pct set 200 --cores N` whenever the
  `cores:` line in `pct config` differs from `plex_lxc_cores` (or is missing).

## Why

A remote 4K HDR10 stream (HEVC → H.264 with tone mapping) buffered every ~17 s.
Plex reported a transcode speed of 0.7x with the container's CPU at ~93% and a
load average near 10 on 4 cores.

Two things were wrong:

1. **The container ran on 4 cores while the role said 6** (and `CLAUDE.md`
   said 8). `--cores` was only passed to `pct create`, so the value never
   reached the existing container. The new task closes that drift.
2. **Hardware transcoding does not work on this GPU.** Every transcode logs
   `Failed to initialise VAAPI connection: 2 (resource allocation failed)`.
   Running Plex's transcoder by hand shows the cause:
   `amdgpu: unknown (family_id, chip_external_rev): (150, 193)` — the
   `radeonsi` driver Plex downloads for itself does not recognise the
   Radeon 8060S (Strix Halo, PCI 1002:1586). The system Mesa (25.2.8) in the
   same container drives the GPU fine (`vainfo` lists H.264/HEVC decode and
   encode), so passthrough is correct; Plex 1.43.6 (latest public on this
   date) simply cannot use it. All transcoding is software.

More cores is the stopgap for (2). pve1 has 32 threads; the guests' allocations
now total 30 (TrueNAS 4, control planes 3×2, workers 3×4, Plex 8).

## Rollout

Proxmox applies a `cores` change to a running LXC through its cgroup, so the
deploy does not restart the container and the task has no `notify`.

## Follow-up fix

The first version of the task's `when` passed `'\\1'` to `regex_search` from a
folded YAML scalar; ansible-core 2.22 rejects that with
`regex_search failed: Unknown argument`, so the first deploy failed at this
task before changing anything. The condition now matches the whole
`cores: N` line and compares it to `'cores: ' ~ plex_lxc_cores`, with no
group argument. The PR dry run only covers `site.yml`, so this role is first
exercised by the deploy; the expression was tested as a real `when:` under
ansible-core 2.22.1.

## Still open

- GPU transcoding stays broken until Plex ships a driver bundle that knows
  Strix Halo (try the Plex Pass beta channel, or report it on the Plex forum
  with the log lines above).
- The Fire TV client in question had Direct Play and Direct Stream disabled,
  which forces a full transcode; enabling them avoids the video transcode.
