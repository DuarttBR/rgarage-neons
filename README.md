# Ryu Garage — Neons

Vehicle lighting panel for FiveM: neons with 18 animations, xenon headlights with 13
colours, free RGB picker, four saved presets per car and a one-key cycle between them.

**[▶ Buy on Tebex](https://ryugarage.tebex.io/package/7506935)** · **[📺 Video](https://www.youtube.com/watch?v=gtb6VOhCyHs)** · **[💬 Discord](https://discord.gg/WutjUKnpsa)** · **[🌐 Website](https://ryugarage.com)**

> This repository holds the **documentation only**. The resource itself is delivered
> through Tebex.

---

<p align="center">
  <img src="images/cover.jpg" alt="Neon System" width="900">
</p>

## Video

<p align="center">
  <a href="https://www.youtube.com/watch?v=gtb6VOhCyHs"><img src="images/video.jpg" alt="Watch the Neon System video" width="900"></a>
</p>

## The panel

<p align="center">
  <img src="images/panel.jpg" alt="Neons panel" width="900">
</p>

## What it does

A four-tab panel, opened from the driver's seat, where everything applies live and is
saved per plate. Park the car, come back tomorrow, it is exactly how you left it.

Other players see it all — neons, animations, RGB cycling and xenon are synced.

## Features

### Two panel sizes
- **Large panel** (default): a live car seen from above. Click a side to switch that neon on or
  off, drag the colour and watch the animation before you use it
- **Compact panel**: the small one in the corner. The player swaps with one button, and
  `Config.Panel` sets the default

### Neons

- Per-position toggles: left, right, front, rear, plus an all-on switch
- **Free RGB colour picker** with six quick swatches
- **RGB Auto** — automatic colour cycling with a speed slider
- **18 animations**: Crisscross, Lightning, 4 Ways, Blink, Snake, All-in-One, Pulse,
  Chase, 2 Sides, Wave, Bounce, Strobe, Heartbeat, Scan, Random, Spiral, Sides, Morse
- Intensity slider and per-animation speed
- **Xenon sync** — headlights follow the neon colour

### Headlights

- Xenon on/off with **13 colours**: White, Blue, Electric Blue, Mint, Lime, Yellow,
  Gold, Orange, Red, Pink, Hot Pink, Purple and UV
- **5 xenon animations**: Blink, Strobe, Heartbeat, Rainbow, ColorShift
- Headlight brightness slider
- Dashboard colour (160 options)

### Extras

- **Keep on when you leave** — the light show stays running on the parked car
- Interior light, left and right indicators, and four-way hazards
- **Showroom camera**: circles the car by itself, never goes through walls, and hands over the
  moment the player moves it
- Draggable panel, unsaved-changes warning, confirmation modals

### Presets

Four named slots per vehicle. Save, load, delete — and cycle through them with a
**single key** (default `O`, rebindable in FiveM's own settings) without opening the
menu at all. The key is opt-in: each player switches it on in the Presets tab.

## Requirements

- [`oxmysql`](https://github.com/overextended/oxmysql)
- [`ox_lib`](https://github.com/overextended/ox_lib) for notifications — or plug in your
  own notify function and skip it
- **OneSync** enabled on the server
- **GTA game build 1604 or newer** (`sv_enforceGameBuild`)
- Internet on the client: the UI loads its fonts and icons from a CDN

The database table is **created automatically** on first start, and old installs are
migrated. The `.sql` file is there for reference only.

## Frameworks

| Framework | Guide |
|---|---|
| vRP, Creative Network, Creative V5 | [INSTALL_VRP.md](INSTALL_VRP.md) |
| VRPeX | [INSTALL_VRPEX.md](INSTALL_VRPEX.md) |
| QBCore | [INSTALL_QB.md](INSTALL_QB.md) |
| ESX | [INSTALL_ESX.md](INSTALL_ESX.md) |
| Standalone | `Config.Framework = "standalone"`, `groups = {}` — no permission checks |

Permission is checked **on the server**, never on the client, and an ACE `admin`
always passes.

## Languages

**Ten languages** — English, Portuguese (BR), Spanish, French, German, Italian,
Russian, Chinese, Japanese and Korean. They cover the panel, the
18 animation names, the 13 xenon colours, tooltips and modals. `Locales.lua` and the
UI language file both ship open.

## Built for a live server

- **Rate limited and sanitised server-side**: every value is clamped and validated
  against a whitelist before it is broadcast, so a crafted packet cannot inject an
  arbitrary animation or colour
- **Adaptive tick**: 50 ms with the UI or an animation running, 200 ms idle
- **LRU cache** of 20 plates, plus a state cache so nothing is re-applied needlessly
- **Cloned plates survive**: listens to `garages:rekeyPlate` and keeps the config on the
  original row through a `fake_plate` alias
- **Pluggable notifications**: ox_lib, your own function in the config, or a runtime
  override from another resource

## Integration

```lua
exports['rgarage_neons']:OpenMenu()            -- client, opens the panel
exports['rgarage_neons']:Notify(myFunction)    -- client, override notifications
```

## What is open

`config.lua`, `Locales.lua`, the SQL file, every framework bridge and the whole UI ship
unencrypted. Core logic is escrow protected.

## Support

Found a bug or need help with the install? Open an issue in this repository.
