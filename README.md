# 7amoody1985's MGU apps

A source for the [MGU Store](https://github.com/robertnisipeanu/mgu-store) on BMW iDrive 7 head units (MGU).
Unofficial: nothing here is made, endorsed or supported by BMW AG.

> [!NOTE]
> The apps here are built on a G05 X5 with iDrive 7. Try them parked first. They come as they are, without
> warranty or support.

## Add it to the Store

In the Store: **Settings → Add source**, type `7amoody1985/mgu-apps` and pick **Releases**. The Store reads
`catalog.json` from this repository's release tagged `catalog`.

## Apps

| App | Version | What it is |
|---|---|---|
| Heritage Cluster (experimental) | 0.6.0 | Classic BMW instrument clusters on the car's 12.3-inch digital cluster, in place of the stock dials: the 2002 Turbo's three round dials in their red panel (white on black by day, lit white at night), the E30 3 Series' analogue cluster (white on black by day, orange at night) with its rolling odometer, the E-series analogue cluster (X5 E53, 5 Series E39) with its warning LEDs and LCDs, the F-series digital display (X5 F15, X6 F16, 5 Series F10, 7 Series F01) in Comfort (white by day, orange at night) and Sport, and the F-series M analogue cluster (M3 F80, M4 F82), by night, by day or following the car's lights. For any iDrive 7 car with the 12.3-inch cluster. Needs the cluster renderer (`cluster-render` 0.8.18 or newer) from the `robertnisipeanu/idrive-apps` source, which the Store installs with it. You pick them from pictures on the head unit. 0.3.2 worked on a G05 X5; 0.6.0 is not yet tried in a car. Screenshots below. |

### Heritage Cluster

0.3.1 was tried in a G05 X5: every cluster came up whole, but the E-series and F-series M sat small in the middle of the cluster, the needles lagged, and the car's own warning lights and strip showed over the app's own. 0.3.2 draws every cluster as big as the glass takes it, leaves the warning lights, indicators, time, outside temperature, range and gear to the car (which draws them over the cluster anyway), keeps the needles moving between the car's samples, and has an Auto look that follows the car's day / night. **0.3.2 was tried on a G05 X5 and works**, with needles that still moved less smoothly than the stock cluster's. 0.3.4 redraws all three clusters closer to photos of the real ones, makes the needles steadier and quicker, and gives the cluster back once the car is parked with nobody in it: up to 0.3.2 the app could hold it for as long as the car's signals answered, which may keep a parked car from going to sleep, so update, or switch it off when you park. 0.3.5 redraws the F-series display from photos of the real one: Comfort white by day and orange at night, Sport red, each with the gear in it (the car's own strip shows it too); and it adds a test setting, off by default, that lets the cluster move the needles itself. 0.4.0 adds the cluster of the E30 3 Series, drawn from photos of real ones: white print on black by day, lit orange at night, its odometer and trip rolling on drums, with a petrol or a diesel rev counter; and the trips of the E-series and F-series M now count tenths. 0.5.0 adds the cluster of the 2002 Turbo, drawn from photos of real ones: three round black dials in the red panel, white print and thin white needles, lit white from the dials' rims at night, with a petrol or a diesel rev counter; changing the cluster, the look or the drive mode no longer lets the stock dials through in between; and it adds a second test setting, off by default, *Faster drawing*, that gives the cluster far fewer pieces to draw, which may make the needles smoother. 0.6.0 gives the app a new screen with pictures of all the dials to pick from, their options, and a *Status* page that says in plain words how it is going; it redraws the E-series, the F-series and the F-series M closer to photos of real ones, with more depth; the F-series M shows the gear under its rev counter and has the M badge as an option, and the F-series display has its EfficientDynamics lettering; coloured print has sharper edges on every cluster. **No version after 0.3.2 has been confirmed in a car yet.** While it runs it replaces the picture on your instrument cluster, so try it parked first; switch it off in its settings, or uninstall it, and the stock cluster is back within seconds. BMW's own warning lights stay on top of it, but it isn't a certified instrument display.

Provided as is, without warranty; use it at your own risk. Not made, endorsed or supported by BMW AG. BMW, M and EfficientDynamics are trademarks of BMW AG.

#### The app on the head unit

Tap a picture, or turn and press the iDrive controller, to pick the dials; switch *On the cluster* on to show them. Next to the large preview are their look (Auto, Day, Night) and the option they have.

![The app's screen, with the dials to pick from](screenshots/heritage/app_dials.png)

| | |
|---|---|
| ![The E30 by day](screenshots/heritage/app_day.png) | ![Status](screenshots/heritage/app_status.png) |

#### Screenshots of the clusters

As the app draws them on the 12.3-inch cluster (rendered on a PC through the app's own engine, at 116 km/h). The Store on the car shows no screenshots, so they are here. The units are in the app's settings.

| | |
|---|---|
| **2002 Turbo (1973-1975), night** | **2002 Turbo, day** |
| ![2002 Turbo, night](screenshots/heritage/e20_night.png) | ![2002 Turbo, day](screenshots/heritage/e20_day.png) |
| **E30 (3 Series, 1982-1994), night** | **E30, day** |
| ![E30, night](screenshots/heritage/e30_night.png) | ![E30, day](screenshots/heritage/e30_day.png) |
| **E-series (X5 E53, 5 Series E39), night** | **E-series, day** |
| ![E-series, night](screenshots/heritage/x5_e53_night.png) | ![E-series, day](screenshots/heritage/x5_e53_day.png) |
| **F-series (X5 F15, X6, 5 and 7 Series), Comfort by day** | **F-series, Comfort at night** |
| ![F-series, Comfort by day](screenshots/heritage/x5_f15_comfort.png) | ![F-series, Comfort at night](screenshots/heritage/x5_f15_night.png) |
| **F-series, Sport** (follows the drive mode) | **F-series M (M3 F80, M4 F82), night** |
| ![F-series, Sport](screenshots/heritage/x5_f15_sport.png) | ![F-series M, night](screenshots/heritage/f80_m3.png) |
| **F-series M, day** |  |
| ![F-series M, day](screenshots/heritage/f80_m3_day.png) |  |

**Which cars.** Any BMW with iDrive 7 and the 12.3-inch cluster (Live Cockpit Professional): every one gives apps the same 1920x720 cluster panel. The layout keeps clear of the G05's driver camera and glass corners, so it fits cars without them too. Units, rev counter (petrol or diesel), the look (Auto, Night or Day) and tank size are settings; on M cars the F-series display follows M Drive's engine mode. Where there is no such panel, the app draws nothing and says why on its own screen.

### No longer here

The RideTube fork (`mdq_ridetube`, `mdq-ridetube-d`) and CarLink (`mdq_carlink`) were listed here until 2026-11-17.
They are personal experiments and are no longer offered in this source; installed copies keep working but get no
updates from it. They now live in [7amoody1985/mgu-apps-lab](https://github.com/7amoody1985/mgu-apps-lab), a test
source that isn't meant for general use. The RideTube fork's source stays at [7amoody1985/ridetube](https://github.com/7amoody1985/ridetube).

## Adding an app

The step-by-step checklist (also for coding agents) is [AGENTS.md](AGENTS.md); in short:

1. Put the built package in `packages/` as `<id>@<x.y.z>.tgz` (not committed: it goes into the release only).
   The package's `package.json` names the same id and version, and it holds no BMW SDK (`node_modules/oap-sdk`).
2. Add the app to `apps.json`: `id`, `kind` (`app` or `tool`), `title`, `description`, `version`, and as needed
   `requires` (`{"<id>": "<min version>"}`, also from other sources), `mguHmi` (`["ID7"]`), `uninstallable`,
   `icon` (a PNG in `icons/`, at most 128 KiB) and `"build": "unit"` for a source package the head unit builds.
   The id takes this source's prefix `mdq_` (`mdq_myapp`), never one BMW or another source uses.
3. Publish: `powershell -File tools\publish.ps1` (Python 3 and the GitHub CLI, signed in). It writes `dist/`
   (`catalog.json`, the packages, the icons) and uploads it to the `catalog` release.
4. Check it as the car sees it: `python -I tools/verify.py` (ends with `all ok`).
5. On the car: **Settings → Check now** in the Store.

The catalog format: [Publishing for the MGU Store](https://github.com/robertnisipeanu/mgu-store/blob/main/docs/PUBLISHING.md).
