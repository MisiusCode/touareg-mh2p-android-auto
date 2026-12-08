# Touareg MH2p: Android Auto navigation on the cluster and HUD

Notes, tools and source from an attempt to get Android Auto navigation (Google Maps, Waze)
out of the centre screen and into the instrument cluster and head-up display of a
2021 VW Touareg CR.

**Car and unit:** Touareg CR 2021, Innovision Cockpit, MH2p head unit,
firmware `MH2p_ER_VWG36_P2869` (MU 2869, part number 760035063B, `H32.487.4_PREMIUM_EU`).

**Everything here is experimental.** It was written by reading the unit's own files and
two open-source projects, tested in simulation on a PC, and then tried on exactly one car.
A mistake can leave the head unit needing service tools. Do not reuse on another
firmware version without redoing the checks in `docs/03-verification.md`.

## Status (2026-12-08)

| Part | What | State |
|---|---|---|
| Dumps | Read-only SD cards that copy firmware files off the unit | Done, 4 cards, all ran on the car |
| A | Turn data (arrow, distance, street) from Android Auto to cluster and HUD | **HUD: street name, distance and a turn arrow per manoeuvre work** (2026-12-08). Needs three pieces: plugin 0.8, the hook in the navigation program (`VW_AA_NavHook`, CrEaK's `dog.so`) and one config line (`VW_AA_HudArrows`). Plugin 0.8.1 (arrow no longer disappears far from a turn, less redrawing) is written, not yet driven. See `docs/08-hud-arrow.md` |
| B | The phone's live map in the cluster | **Blocked at the first on-car step.** With fifthBro's hook library preloaded into `gal`, Android Auto did not connect and the hook wrote no log. A step card (A/B/C) to find the failing part is built, results outstanding. See `docs/06-part-b-map.md` |

## For another developer

`HANDOFF.md` gathers everything in one page: the car, the shop patch to watch for, what
works, how the HUD arrow was solved, where the live map is stuck, and what the owner can share.

## Next steps

1. Build plugin 0.8.1, drive it: arrow stable from the first announcement? Still blinking
   every 2 s? Arrow on "continue" stretches?
2. Live map: run the `VW_AA_GalHook_v3_steps` card one step per run (A dummy setting,
   B library loaded but passive, C hook active) and note at which step Android Auto stops
   connecting.
3. Later: a real "phone disconnected / route ended" signal instead of the 90 s timeout.

## Layout

| Path | Contents |
|---|---|
| `docs/01-unit.md` | The unit: firmware, partitions, displays, update history, the patch it came with |
| `docs/02-prior-art.md` | The projects this builds on and how each works |
| `docs/03-verification.md` | What was checked against the P2869 firmware, and how |
| `docs/04-part-a-plugin.md` | The plugin: design, event translation, install, switches |
| `docs/05-test-log.md` | On-car results, real Android Auto events, the open arrow problem |
| `docs/06-part-b-map.md` | Plan for the live map |
| `docs/07-how-to.md` | Making a card, running it, converting the HMI image, building the plugin |
| `docs/08-hud-arrow.md` | The HUD arrow: hook in the navigation program, plugin follow mode, the config change |
| `dump-cards/` | Scripts of the four dump cards |
| `plugin/` | Plugin source, installer, PC test harness, built jars |
| `logs/` | Install log and plugin logs of the drives, one file per plugin version / test |

## Not in this repository, on purpose

- **Firmware files** from the dumps (`lsd.jxe`, `gal`, libraries, `app.tar`, the converted
  `lsd_p2869.jar`). They are VW's software. Keep them on a local disk.
- **`Dump3/private`**: licence (FEC) and settings data tied to the car.
- **The MH2p SD ModKit files** (`Data/`, `Meta/`). Get them from
  [LawPaul/MH2p_SD_ModKit](https://github.com/LawPaul/MH2p_SD_ModKit); the cards here used
  commit `82f9452401` (2025-03-04).

`logs/` contains street names from the test drives.

## Credits and licence

- **a78c7 / plafp**, [touareg-cn-carplay-mods](https://github.com/plafp/touareg-cn-carplay-mods)
  (GPL-3.0): how to feed the VW cluster service, plugin registration, installer structure.
- **fifthBro**, [mh2p-cluster](https://github.com/fifthBro/mh2p-cluster) and the Audi fork
  [CrEaK/mh2p-cluster](https://github.com/CrEaK/mh2p-cluster) (CC BY-NC-SA 4.0): Android Auto
  event meanings and the event-to-arrow rules; the map hook that Part B would use.
  CrEaK's navigation hook (`komo_hook.c` / `dog.so`, `addneeded`; GPL-3.0-or-later, beta5 / beta6,
  Nov / Dec 2026) is what makes the HUD arrow possible; it is used unmodified.
- **LawPaul**, [MH2p SD ModKit](https://github.com/LawPaul/MH2p_SD_ModKit) (CC BY-NC-SA 4.0):
  the SD card update mechanism.
- **luka-dev**, [jxe2jar](https://github.com/luka-dev/jxe2jar): converting the HMI image.

The plugin and installer are GPL-3.0 (`LICENSE`). Because they build on non-commercial
work, treat the whole thing as personal, non-commercial use only.
