# Minute Blocks Store Listing

## Basic Info

- Title: Minute Blocks
- Developer: cmore
- Category: Faces
- Type: Watchface
- Version: 1.5.1
- Website URL: https://github.com/cmore-zz/pebble-minute-blocks
- Source code URL: https://github.com/cmore-zz/pebble-minute-blocks
- Support email: pebble@cmore.org

## Platforms

- OG Pebble
- Steel
- Time/Time Steel
- Time Round
- 2
- 2 Duo
- Time 2
- Round 2

The PBW currently targets `aplite`, `basalt`, `chalk`, `diorite`, `emery`, `flint`, and `gabbro`.

## Short Description

A blocky digital watchface with minute-by-minute geometry, pixel text, and configurable corner "complications" on rectangular Pebble watches, and centered complications on round Pebble watches (two on Pebble Time Round, four on the larger Pebble Round 2).

Includes a launch animation, optional kinetic animations, and a larger-block option for the hour and minute ring on Pebble Time 2.

## Description

_Paste the plain-text block below into the portal's description field — it renders no markdown, so emphasis is done with CAPITALS, not `**bold**`. The headline plus the first paragraph is enough if you want it short. Everything after this section (Release Notes, Animations, Assets, etc.) is maintainer reference, not pasted._

TELL TIME IN BLOCKS: chunky pixel digits for the hour, ringed by twelve markers that fill in block by block as the minutes pass.

Configurable complications show date, weather, battery, Bluetooth, or steps. On Pebble Round 2, up to four details stack beside the hour in a choice of three text sizes. They stay visible or hide until you shake the watch (or wake the backlight on supported firmware), and every element's color is customizable. Weather comes from Open-Meteo via the phone's location — no API key needed. Readings expire after two hours so a disconnected watch does not keep showing old temperatures.

On launch the face sweeps into place clockwise and settles with a pulse. Two optional extras, both off by default: a subtle SECONDS sweep, and a KINETIC mode that animates the blocks falling into place, smashing together when a marker completes, and cascading off the bottom at the top of the hour.

Pebble Time 2 also offers a LARGE BLOCKS setting for a bolder hour and minute ring. Choose Normal or Large in settings.

## Release Notes — 1.6.0

- Redesigned the Pebble Round 2 layout with larger minute blocks and up to four details beside the hour.
- The hour adjusts to the width of the details and the two are centered together. The hour returns to the center when details are hidden.
- Round 2 settings list details in display order and offer Small, Normal, and Large text.

## Release Notes — 1.5.1

- Refreshed screenshots and smooth animation previews across supported watches.
- Added Pebble Time 2 Large-block previews without complications.

## Release Notes — 1.5.0

- Improved plugin support: choose a source and any of its available readings directly for each complication.
- Show multiple readings from one plugin, such as calendar time and event name, or weather temperature and wind. Temperature ranges appear when the provider supplies high and low values.
- Clearer source selection and compact weather/calendar formatting, including times that follow your selected clock format.
- Favorites and built-in fallbacks remain available, including on older companions without plugin support.

## Release Notes — 1.3.2

- Refresh the watchface layout after dismissing a full-screen notification or returning from a system menu, so the remaining bottom banner is accounted for immediately.

## Release Notes — 1.3.1

- PT2 Large mode now mixes larger fragments into kinetic smash animations, making the burst easier to see.

## Release Notes — 1.3.0

- Added a preference to show or hide the leading zero in 24-hour mode (shown by default).
- PT2 Large mode now centers all two-digit hours by their visible pixels, including 01 and 21, while keeping the symmetric 11 centered.
- PT2 Large mode checks the size and position of visible complications and temporarily shrinks the ring and hour when needed to prevent overlap, including long forecast ranges. Short values keep the full-size layout.

## Release Notes — 1.2.2

- Restored a visible final launch pulse in PT2 Large mode: the ring now breathes inward, then returns to its resting position.

## Release Notes — 1.2.1

- Moved the large PT2 minute ring closer to the screen edges.
- Limited its launch pulse to keep the larger blocks inside the display.

## Release Notes — 1.2.0

- Added optional larger hour and minute-ring blocks on Pebble Time 2.
- Added reveal when the backlight turns on, on supported firmware.
- Cached weather now expires after two hours, including across watchface restarts.
- Changing weather units hides the old reading until fresh data arrives.
- Improved handling of weather errors, missing readings, and request timeouts.
- Updated connection APIs and rebuilt with Pebble SDK 4.33.1.

## Animations

On launch the face assembles itself: the hour and the minute ring sweep into
place clockwise, then the ring settles with a small pulse. This plays every time
the watchface loads, on any configuration.

The two features below are optional — enable them in the Pebble app settings.

A subtle seconds indicator can sweep the ring: set it to never show, reveal on a
wrist shake, or stay always on (always on affects battery life).

A "Kinetic" mode (off by default) adds playful motion to the blocks:
* a new block falls into place as each minute ticks (minutes 1–4 of every five)
* the four blocks stretch apart and then smash together as a five-minute marker completes
* all twelve blocks cascade off the bottom of the screen at the top of each hour

<img src="animations/falling-block.gif" width="288" alt="A minute block falling into place">

<img src="animations/smash-and-cascade.gif" width="288" alt="The marker smashing shut and the top-of-hour cascade">

The animations run in short bursts rather than as a constant draw, so they stay
light on battery: with Kinetic on and seconds off, Battery+ estimated roughly two
weeks on a Pebble Time 2 (an estimate that varies by watch and use). Always-on
seconds has a greater effect on battery life.

## Additional Customization

Watch face element colors can be customized, and (as mentioned above) "complication" slots can be filled with any of the available sources. (Currently options include temperature, temperature forecast, date, steps, etc.)

## Privacy Notes

- Location is used only for weather lookup.
- Weather requests are sent to Open-Meteo from PebbleKit JS on the phone.
- Step counts are read from Pebble Health on the watch.
- Settings are stored locally by the Pebble app.

## Attribution

The [Visitor](https://www.dafont.com/visitor.font) font is a Freeware font by Aenigma (Brian Kent) and was downloaded from DaFont.

## Assets

### Screenshots

| Platform | Normal | Active complications | Event overlay | Active overlay |
| --- | --- | --- | --- | --- |
| OG Pebble / Steel / Pebble 2 (`aplite`) | [`aplite-normal.png`](screenshots/aplite-normal.png) | [`aplite-active.png`](screenshots/aplite-active.png) | [`aplite-overlay.png`](screenshots/aplite-overlay.png) | [`aplite-overlay-active.png`](screenshots/aplite-overlay-active.png) |
| Pebble Time / Time Steel (`basalt`) | [`basalt-normal.png`](screenshots/basalt-normal.png) | [`basalt-active.png`](screenshots/basalt-active.png) | [`basalt-overlay.png`](screenshots/basalt-overlay.png) | [`basalt-overlay-active.png`](screenshots/basalt-overlay-active.png) |
| Pebble Time Round (`chalk`) | [`chalk-normal.png`](screenshots/chalk-normal.png) | [`chalk-active.png`](screenshots/chalk-active.png) | - | - |
| Pebble Round 2 (`gabbro`) | [`gabbro-normal.png`](screenshots/gabbro-normal.png) | [`gabbro-active.png`](screenshots/gabbro-active.png) | - | - |
| Pebble 2 SE (`diorite`) | [`diorite-normal.png`](screenshots/diorite-normal.png) | [`diorite-active.png`](screenshots/diorite-active.png) | [`diorite-overlay.png`](screenshots/diorite-overlay.png) | [`diorite-overlay-active.png`](screenshots/diorite-overlay-active.png) |
| Pebble 2 Duo (`flint`) | [`flint-normal.png`](screenshots/flint-normal.png) | [`flint-active.png`](screenshots/flint-active.png) | [`flint-overlay.png`](screenshots/flint-overlay.png) | [`flint-overlay-active.png`](screenshots/flint-overlay-active.png) |
| Pebble Time 2 (`emery`) | [`emery-normal.png`](screenshots/emery-normal.png) | [`emery-active.png`](screenshots/emery-active.png) | [`emery-overlay.png`](screenshots/emery-overlay.png) | [`emery-overlay-active.png`](screenshots/emery-overlay-active.png) |

PT2 block-size comparison: [`emery-blocks-normal.png`](screenshots/emery-blocks-normal.png)
and [`emery-blocks-large.png`](screenshots/emery-blocks-large.png). Use the large
preview (without complications) as an additional PT2 screenshot when updating the listing.

Regenerate screenshots with:

```sh
just screenshots
```

The store accepts up to 5 screenshots per platform and supports **animated
GIFs**, but each must match the platform's native resolution. The clips below
are 144×168, so they upload to the **basalt** collection. To show the animation
on another platform, recapture it there at that platform's size:
`just capture-animation --scale 1 --emulator <platform> ...`.

### Animation clips (basalt, 144×168)

- [`animations/falling-block.gif`](animations/falling-block.gif) — a minute block falling into place
- [`animations/smash-and-cascade.gif`](animations/smash-and-cascade.gif) — marker smash + top-of-hour cascade

### Animation clip (PT2, 200×228)

- [`animations/emery-large-smash-and-cascade.gif`](animations/emery-large-smash-and-cascade.gif) — Large blocks, no complications, marker smash + top-of-hour cascade

The GIFs render exact 20 ms animation steps at 50 fps in a temporary capture-only
build. Simulator stalls cannot skip frames. Capture scripts shut down each
emulator after its platform's assets are finished.

### Marketing banner

[`marketing-banner.png`](marketing-banner.png) — a 720×320 first draft (title in
the Visitor pixel font over the basalt + chalk screenshots on black). The portal
lists a banner as a required upload. Refine or replace it as you like, and
confirm the exact size against the template on the portal's Appstore Assets page.

### Icons

- Icon source crop: `store-assets/icons/minute-blocks-icon-source.png`
- Large list icon: `store-assets/icons/minute-blocks-list-144.png`
- Small list icon: `store-assets/icons/minute-blocks-list-80.png`
- PBW menu icon: `resources/images/menu_icon.png`

## Publish Checklist

- Release to both the Pebble Appstore and [Rebble](https://dev-portal.rebble.io/), and attach the PBW to the GitHub release.
- For an existing Rebble listing, select Minute Blocks → New Release, enter the release notes, upload the same versioned PBW, and verify the published version.
- Upload `build/pebble-minute-blocks.pbw`.
- Upload at least one screenshot per supported platform collection (up to 5 each).
- Lead with an animation GIF (`animations/`) as a screenshot on the color platforms.
- Refine and upload the marketing banner (`marketing-banner.png`, 720×320).
- Upload large and small listing icons.
- Keep the description field short — the bold pitch plus one paragraph.
- Add website, source, and support links if available.
- Verify `private` visibility before publishing publicly.
- Increment `version` in `package.json` for each released PBW.
