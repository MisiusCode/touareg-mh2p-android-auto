# The HUD arrow (working since 2026-12-08)

Result: with Android Auto guiding, the HUD shows a turn arrow that changes per manoeuvre,
next to the street name and distance the plugin already delivered. Three pieces:

| Piece | What | From |
|---|---|---|
| `VW_AA_NavHook` | A small library loaded into the navigation program so its picture service draws the "follow" scene without a factory route | CrEaK's `dog.so` (navhook8), unmodified, GPL-3.0-or-later |
| Plugin 0.8 / 0.8.1 | Tells the hook when the phone guides and sends the manoeuvre in the form the picture service expects | this repo |
| `VW_AA_HudArrows` | One config line + one template so the VW HUD's follow scene draws an arrow per manoeuvre instead of one fixed picture | this repo |

Everything below was checked against this car's dump (`navStartup` build
`MIB2P_MAIN_21_26_3`, 47,923,536 bytes) and then run on the car.

## Why earlier attempts failed

The HUD picture is drawn by `navStartup` (class `ce_dev::KomoViewService`, view 0 cluster,
view 1 HUD). It accepts `setRouteInfo` at any time but only shows a scene while the factory
navigation guides. That is what 0.4 / 0.5 measured from the outside (`05-test-log.md`).

## Piece 1: the hook in the navigation program

Source: [CrEaK/mh2p-cluster](https://github.com/CrEaK/mh2p-cluster), beta5 (29 Nov 2026) and
beta6 (7 Dec 2026), files `komo_hook.c`, `addneeded.c`, `navhook.sh`.

- `dog.so` is loaded with the navigation by naming it as one more dependency (DT_NEEDED) of
  `/mnt/app/navigation/libwatchdog.so`. The helper `addneeded` adds and removes that entry;
  the file keeps its size.
- When its switch file `/mnt/app/eso/bin/apps/cluster/komo_hook` exists, the hook patches
  the vtable of `KomoViewService` so `setRouteInfo` shows the follow scene while
  `/tmp/komo_follow` exists (`1` both views, `01` HUD only, `0` hands off).
- It only acts on builds it knows. This car's `navStartup` matches CrEaK's "P2873" entry
  exactly: vtable `0x02d092d8`, engine vtable `0x02d0e748`, the six slots used, no RELRO.
- Own log `/tmp/komo_hook.log`; fail counter `/mnt/ota/modkit/komo_hook_fails` (the hook
  switches itself off after repeated failed starts).
- `sentinel.input` does not cover the navigation folder, so the changed `libwatchdog.so` is
  not flagged.

Installer (`VW_AA_NavHook`, step card): every run moves one step, `stock -> loaded -> hooked`.
"loaded" = library present and doing nothing, to prove the factory navigation still starts.
It checks the `navStartup` size, rehearses add and remove on a copy first, keeps
`libwatchdog.so.orig` on the unit and a copy on the card. Rollback from any step with
`uninstall.txt`. Like all cards here it deletes `/mnt/persist_new/servicemgrmibhigh.sh` first
so the shop's startup wrapper is left alone.

## Piece 2: plugin follow mode (0.8, 0.8.1)

See `04-part-a-plugin.md`, "0.8 and 0.8.1". In short: while Android Auto guidance is live and
the switch file exists, the plugin writes `/tmp/komo_follow` and calls
`DSIKOMOView.setRouteInfo` on the HUD view with a pair of elements (a blank route element and
a type-3 manoeuvre element).

## Piece 3: arrows in the VW follow scene

First on-car result with pieces 1 and 2: the HUD picture appeared, but as **one fixed
straight arrow**. Cause, in `/mnt/app/navigation/config/application_configuration.json`:

```
"komoview_style_variant_5": {            <- the VW HUD style, 156x82 at y 158 of 480x240
    "follow_mode": { "background_image" : "assets/olympia/olymp2/156x82/follow/background.png" }
```

`background.png` is that straight arrow. The Audi styles build the same scene from an SVG
template with a `%ARROW%` placeholder and a folder of arrow pictures. Those assets are on the
VW unit too: `assets/olympia/olymp1/210x136/follow/arrows/` (64 PNG, 50x50) and `flags/` (10).

What `FollowModeSceneConfiguration::parse_configuration` in `navStartup` does (disassembled):
reads `svg_template_path`, `maneuver_arrows_path`, `maneuver_flags_path`, `background_image`,
`show_fractional_part_in_round_numbers`; a missing key is logged and left empty; the scene is
accepted when a template **or** a background is set.

`VW_AA_HudArrows` replaces the one `background_image` line by

```
"svg_template_path" : "assets/olympia/olymp2/156x82/follow/vwaa_follow_hud.svg",
"maneuver_arrows_path" : "assets/olympia/olymp1/210x136/follow/arrows/",
"maneuver_flags_path" : "assets/olympia/olymp1/210x136/follow/flags/"
```

(on one line, so the file keeps its line count; 28,688 -> 28,833 bytes) and adds the template:
viewBox 156x82, only `<image xlink:href="%ARROW%" x="43" y="6" width="70" height="70"/>`.
The original config is kept as `.vwaa_orig` on the unit and in `backup/` on the card;
rollback gives the byte-identical file back.

Side effect: the factory navigation uses the same follow scene between manoeuvres, so its
white straight arrow becomes the blue Audi-style arrow. Its intersection picture near a turn
(scenes `prepare` / `action`) is unchanged.

## On-car results (2026-12-08)

- NavHook step 1 and 2: factory navigation unaffected. Hook log: `hooked setRouteInfo of
  KomoViewService (P2873, MIB2P_MAIN_21_26_3, ...)`, `view 0: follow scene on (style 5 ...)`,
  `start counted as good`. Plugin: `FOLLOW: HUD view reports visible after 1 pairs`,
  `KOMO hud visible=true`.
- HudArrows: arrows shown and judged good. Some arrows blinked or disappeared.
  - Disappearing: beyond 300 m the plugin sent the "prepare" symbols (28 / 29 / 31) that the
    cluster text channel uses; the arrow set has no picture for them. Fixed in 0.8.1 (sent as
    13 / 21 / 25 to the picture service). Inferred from the file list, not yet re-driven.
  - Blinking: 0.8 sent a new pair at every distance step. 0.8.1 sends only when the arrow
    changes, plus every 2 s. Whether the 2 s resend is visible is open.
- After stopping the route or unplugging, arrow / street / distance stay for up to 90 s: the
  phone sends no "route ended" and nothing on unplug; the plugin ends the session after 90 s
  without events (`RECENT_MS`). 30 s was tried on paper and rejected for now, because the
  phone also goes silent while the car stands (red light).

## Open

- Drive 0.8.1 (not built or driven at the time of writing).
- Type 11 / direction 0 ("continue") may have no picture either.
- A real disconnect signal instead of the 90 s timeout (candidate: the smartphone
  integration service's device list).
- The stock intersection-map picture cannot be fed from the phone (needs factory route
  geometry).
- The phone sends a 512x512 turn image (`gal.json`: `navigation.nextTurn.useImage`); unused.

## Licence note

`dog.so` and `addneeded` are CrEaK's work under GPL-3.0-or-later; ship them only together
with their source (`komo_hook.c`, `addneeded.c`, `id_rename.h`, `build.sh`, `COPYING`).
