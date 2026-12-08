# Handoff — Touareg CR MH2p (P2869), Android Auto in the cluster

A summary for another developer (for example the "Touarego" author on touareg-freunde.de, or
anyone working from fifthBro's / a78c7's projects) to check against their own work. It gathers
what this car is, what has been tried, what was measured, and what the owner can share.

Everything here is documentation and measurement. This repository does **not** contain the
Android Auto receiver hook, any firmware binary, or build/install material for the piece that
loads into the `gal` process — that part was not produced here. Pointers to the public source
for it are in `docs/02-prior-art.md`.

---

## 1. The car

| Item | Value |
|---|---|
| Model | VW Touareg CR, 2021 |
| Train | `MH2p_ER_VWG36_P2869` |
| Part number | 760035063B |
| Software | `H32.487.4_PREMIUM_EU`, image `CLU28_MMX2P_VW_ER_G36_029PROD` 2185.54.0 |
| Supplier | ALPINE, branch `rel/CLU28_newPDK`, build 23 Aug 2021 |
| HMI framework | VW `de.vw.mib.*` (NOT Audi `de.audi.*`), 6.37.7.SR5, J9 1.18, DSI 2_101 |
| OS | QNX; `/mnt/app` qnx6 ~1.1 GB |

Full detail: `docs/01-unit.md`.

**Important difference from Porsche/Audi:** the HMI is VW's own framework, so the Audi-targeted
cluster forks do not re-target by a string swap. See `docs/02-prior-art.md`.

## 2. The shop patch already on the unit (read this first)

The car was bought used with an unknown fullscreen CarPlay/AA mod already installed (installed
4 Mar 2026, right after a firmware update to P2869). What is on the unit:

- A 138-byte `servicemgrmibhigh` wrapper (original kept as `servicemgrmibhigh0`) that links
  `/mnt/ota/challenge.pub` → `/ifs/challenge.pub`.
- A modified `autorunner`.
- A fullscreen AA/CarPlay resource mod (`viewhandler.zip`).

`apps/gal` and `apps/dio_manager` are still the stock Aug-2021 files, so Android Auto itself was
not touched. Details and the exact bytes: `docs/01-unit.md`, section "The patch the car came with".

**Consequence for any installer:** packages that require exact stock files, or that install their
own startup wrapper / bundle 97, will refuse or will fight this patch. Touarego's installer and
the ModKit hook both fall in this group. This car needs an approach that leaves the existing
wrapper alone. All cards in this repo deliberately skip the ModKit startup hook for that reason.

## 3. What works today (2026-12-08)

With Android Auto guiding, the HUD shows **street name, distance and a turn arrow per
manoeuvre**. Three pieces, all installed by SD cards that skip the ModKit startup hook:

- Plugin `VWAndroidAutoNav` 0.8 (this repo, `plugin/`), an HMI add-on jar (bundle 97): street
  and distance through the cluster navigation data, suppresses the "navigation on mobile
  device is active" message, and since 0.8 drives the HUD picture ("follow mode").
- `VW_AA_NavHook`: CrEaK's `dog.so` loaded into `navStartup` as an extra dependency of
  `libwatchdog.so`. It lets the picture service show its follow scene without a factory route.
- `VW_AA_HudArrows`: one line of `application_configuration.json` so the VW HUD's follow
  scene uses a template and the Audi arrow pictures that are on the unit anyway.

Details, addresses and logs: `docs/08-hud-arrow.md`.

## 4. The arrow: what did not work, what did

Measured over several drives (`docs/05-test-log.md`):

- The phone's manoeuvre, written to the cluster navigation lists (751/838) and to
  `ASLNavBAPAPI` exactly as the factory navigation does, produces street + distance but no arrow.
- The HUD/cluster **arrow is a drawn picture**, not data: `videoencoderservice.json` has one
  encoder block `HUD` (`/dev/mlb/isoTX1`) and one `CLUSTER` (`/dev/mlb/isoTX2`); on the cluster
  display (id 4) the factory map is layer **33** and a layer **103** is stacked on top at
  every manoeuvre.
- The picture service (`DSIKOMOView`, instances 0 cluster / 1 HUD) accepts a manoeuvre from
  the HMI side but shows nothing while the factory navigation is not guiding.
- **Solution (CrEaK, Nov 2026):** hook `ce_dev::KomoViewService::setRouteInfo` inside
  `navStartup` so the follow scene is shown on request. This car's `navStartup`
  (`MIB2P_MAIN_21_26_3`, 47,923,536 bytes) is identical in the relevant tables to the Audi
  build the hook calls "P2873"; it ran here unmodified on 2026-12-08.
- VW-specific extra: the VW HUD style's follow scene is one fixed picture (a straight
  arrow). `VW_AA_HudArrows` switches it to the template + arrow-folder form.

Still open: the cluster's own manoeuvre view (marker `vwaa_box`, untested), the stock
intersection-map picture (needs factory route geometry, not feedable from the phone), a
disconnect signal (today: 90 s timeout).

## 5. The live-map plan and what was verified against this car

Full plan and stages (B0–B5): `docs/06-part-b-map.md`. In short, join two published halves:

- **Android Auto side:** fifthBro's receiver hook (phone → H.264 into a shared ring
  `/cluster_h264_shm`). Source is public — see `docs/02-prior-art.md`. *This half was not built
  or packaged in this repo.*
- **Renderer side:** the a78c7 / Touarego `cl_render` + `clusterd`, which read that ring and
  already run on P2869 for CarPlay.

Checked against this car's own files (from the dumps):

- `/usr/lib/libscreen.so.1` present; `apps/gal` links the screen + NvMedia + protobuf libraries
  its receiver side needs.
- `cl_render` (from Touarego) needs only `libscreen`, `libEGL`, `libGLESv2`, `libz`, `libm`, `libc`.
- `gal` is started by `smartphone_integrator` from `/run/enforcer/eso/bin/apps`, 2 setup + 2
  runtime retries. The `LD_PRELOAD` route through the `gal` child's `envs` in
  `smartphone_integrator.json` on `/dev/fs0p1` was chosen (what Touarego does for CarPlay);
  see section 7 for the result.
- Cluster map is layer 33; a new map layer stacks above it the way 103 does.
- Free space: `/mnt/app` 943 MB free, `/mnt/ota` 8.1 GB free. Plenty.

## 6. What the owner can share

- The four read-only dumps (`dump-cards/` produced them) and the extracted `app/` tree, which
  include: `/etc/eso/production/*.json` (gal, smartphone_integrator, videoencoderservice,
  videoovermost), `/etc/config/*.conf` (display, dicluster, winmgr), partition file lists, and
  the stock `apps/gal`, `apps/dio_manager`, libraries.
- The plugin logs, including `vwaa_keep.log` with the full cluster-layer / KOMO-view recording
  of a factory-nav drive and an Android-Auto drive (`logs/2026-11-27_*`).
- `partb_info.txt`: on-car free space and file lists.
- Note that firmware binaries and the owner's private/licence partition are **not** in this
  public repo; they can be sent directly to a developer on request.

## 7. Where the live map stands

- Tried (early Dec 2026): fifthBro's released `gal_cluster.so` (the v0034 build; the newer
  v1105 binary was rejected because it reads the VIN and writes seal files to
  `/mnt/persist_new`), loaded with `LD_PRELOAD` in the `gal` child's `envs` in
  `smartphone_integrator.json`. The stock `mirrorlink` child already uses `LD_PRELOAD` there,
  so the mechanism itself is stock. The hook's layout assumptions (`MessageRouter` endpoint
  table, vtable slots, `shared_ptr` callback) were compared with this car's
  `libautoreceiver.so` and match.
- Result on the car: Android Auto did not connect, and the hook left no log anywhere.
  Unknown which of three things failed: the launcher rejecting the changed entry, `gal` not
  starting with the library, or the phone refusing the extra display. Rolled back.
- Next: the step card `VW_AA_GalHook_v3_steps` (A: dummy `envs` entry, B: library loaded with
  `GAL_CLUSTER_MERGE=0`, C: hook active). Not yet run to a result.
- After that, still to do: the renderer (`cl_render` from a78c7 / Touarego reads the same
  `/cluster_h264_shm` ring and binds displayable 33), who starts it without the ModKit boot
  hook, and the plugin switching between factory map and phone map.

Rules that held so far: one change per SD card, a rollback card prepared first, never touch
the boot chain or the shop's `servicemgrmibhigh` wrapper. See `docs/06-part-b-map.md`.
