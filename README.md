<div align="center">

# ORBIT Observatory

**What flew across the sky?** Draw the path you saw, compare possible matches and fly up to the satellite.

[**Get the Mac preview**](https://github.com/artemoffM8/ORBIT-Observatory/releases/tag/v1.4.0) &nbsp; · &nbsp; [Watch the 24-second film](https://github.com/artemoffM8/ORBIT-Observatory/releases/download/v1.0.0/ORBIT-Observatory.mp4) &nbsp; · &nbsp; [Vertical cut](https://github.com/artemoffM8/ORBIT-Observatory/releases/download/v1.0.0/ORBIT-Observatory-Vertical.mp4) &nbsp; · &nbsp; [First night guide](docs/first-night.md)

<a href="https://github.com/artemoffM8/ORBIT-Observatory/releases/tag/v1.4.0"><img src="images/panorama.png" width="100%" alt="ORBIT Observatory in Chamonix, showing a predicted 1.61-second satellite transit across the Moon with the sky chart and four event cards"></a>

**macOS 14+** &nbsp; / &nbsp; Apple silicon &nbsp; / &nbsp; SwiftUI · Metal · SGP4 &nbsp; / &nbsp; English · Русский &nbsp; / &nbsp; [OrbitTrace source](https://github.com/artemoffM8/OrbitTrace)

</div>

> **Public preview 1.4.0** · The app is ad hoc signed and has no Apple notarization. macOS may block it. You can explore the full gallery and both films without installing anything. [Build details and known limits](docs/verification.md)

## New in 1.4 · Panorama

Pick an event along the bottom to see its path across the sky. Open **Timeline** to plan the whole night. When the bundled orbits expire, **Update orbits** appears beside the featured event.

Draw across the full width of the window in Rewind. When two objects share a generic label such as **OBJECT X**, the NORAD number tells them apart. Pick a rocket body and choose **Fly to stage** to see a model without solar panels.

## One line in the sky, two catalog entries

Rewind compares direction, time and angular distance, then lists the satellites that fit your line. The line below fits the ISS and Crew Dragon 13. The Dragon was docked to the station that day, so ORBIT shows one visible track and names both. Replay the pass, then follow the station from the mountains to orbit and come back to your line.

No match late in the evening? The satellites may all be in the shadow of the Earth. ORBIT says so and offers the nearest time with a visible pass.

| **01 &nbsp; Trace the pass** | **02 &nbsp; Follow the candidate** |
| --- | --- |
| [![Rewind identifies the ISS with Crew Dragon 13 docked as one visible track](images/rewind-1.4.png)](images/rewind-1.4.png) | [![Illustrative ISS model flying above the sunlit limb of Earth](images/in-orbit.jpg)](images/in-orbit.jpg) |
| Try a sample, draw your own path or refine the time. | Rotate the model, replay the ascent or return to the horizon. |

## [OrbitTrace](https://github.com/artemoffM8/OrbitTrace) · Inside Rewind

OrbitTrace is the open-source Swift package behind the satellite search. It runs offline on macOS 14+ and uses SGP4 to predict which satellites could have crossed your sky.

**Does drawing faster change the result?** The [matcher](https://github.com/artemoffM8/OrbitTrace/blob/main/Sources/OrbitTrace/TraceMatcher.swift#L35) samples the sketch and each predicted arc at 17 points spaced by angular distance. It ignores pen speed. If you remember how long the pass lasted, you can enter that estimate separately.

**Why keep two names for one light?** ORBIT shows a docked spacecraft together with its station. It treats a station module such as Nauka as part of the ISS when their trajectories coincide. The package keeps the full ranking and offers [optional grouping](https://github.com/artemoffM8/OrbitTrace/blob/main/Sources/OrbitTrace/StationGrouping.swift) for objects less than 1 km from the ISS or Tiangong at all 17 time samples. Formation pairs such as TerraSAR-X and TanDEM-X stay separate.

| Benchmark on 1,295 simulated tracks | Result |
| --- | ---: |
| Correct first choice without a duration | 1,264 |
| Correct first choice with a duration estimate | 1,267 |
| Strong matches with the true satellite in the catalog | 599 correct, 0 wrong |
| Strong matches after removing the true satellite | 12 wrong |

The same orbital model generated and matched these tracks. **Real-world identification accuracy remains unmeasured.** A separate [Skyfield check](https://github.com/artemoffM8/OrbitTrace#independent-geometry-check) compares positions at six observing sites.

**[Run the benchmark](https://github.com/artemoffM8/OrbitTrace#try-it)** with `./check.sh` from the package root. The [tests](https://github.com/artemoffM8/OrbitTrace/tree/main/Tests/OrbitTraceTests) require full Xcode and run offline.

## A night in Chamonix

Four moments from one observing window. Two satellites approach each other in the sky, a pass clears the skyline, a satellite crosses the Moon and the waning Moon rises over the mountains.

<p align="center">
  <a href="https://github.com/artemoffM8/ORBIT-Observatory/releases/download/v1.0.0/ORBIT-Observatory.mp4"><img src="images/one-night.gif" width="800" alt="Accelerated preview of the four modeled events in the ORBIT film"></a>
  <br>
  <em>Accelerated preview · Full film in <a href="https://github.com/artemoffM8/ORBIT-Observatory/releases/download/v1.0.0/ORBIT-Observatory.mp4">16∶9</a> and <a href="https://github.com/artemoffM8/ORBIT-Observatory/releases/download/v1.0.0/ORBIT-Observatory-Vertical.mp4">9∶16</a> · 24 seconds · 30 fps</em>
</p>

| **Live Sky** | **Virtual telescope** |
| --- | --- |
| [![Twilight sky chart with satellite trajectory and visibility filters](images/sky.jpg)](images/sky.jpg) | [![A modeled crossing of the Moon by STARLINK-3270](images/transit.jpg)](images/transit.jpg) |
| Find a satellite by name or NORAD ID. See what clears your horizon and which passes might be visible. | Scrub a 1.61-second crossing. The enlarged silhouette helps you follow the predicted path. |
| **Lunar eclipse · Los Angeles** | **Solar eclipse · Reykjavík** |
| [![Red Moon in the shadow of Earth](images/eclipse-0.jpg)](images/eclipse-0.jpg) | [![Illustrated solar corona at totality](images/eclipse-1.jpg)](images/eclipse-1.jpg) |

## Satellites crossing the Sun

[![A modeled 3.54-second crossing of the Sun by SENTINEL-3A with an eye safety warning below](images/solar-transit.jpg)](images/solar-transit.jpg)

ORBIT finds the moments when a satellite passes in front of the Sun as seen from your site. The bundled catalog has 13 such crossings over Chamonix in one day. The satellite is enlarged and the solar surface is illustrative.

> **Never look at the Sun without protection.** Use certified eclipse glasses (ISO 12312-2). A telescope, binoculars or camera needs a solar filter in front of each objective lens. Never use eclipse glasses with optics.

## Try it offline

Choose **Explore a 24-hour replay**, leave the site at **Chamonix** and choose **Search events**. Look for **50199** and open **Lunar transit**. You can replay the crossing long after the bundled catalog expires.

For an upcoming night, choose a site, inspect the skyline and bookmark events. ORBIT can suggest up to three sessions, check for overlaps and export a calendar file. The orbit window is shown separately from the seven-day planner.

- **Data** · The app includes a dated replay with 1,665 objects, including 81 rocket bodies. Live Sky uses your Mac clock and hides satellite predictions outside the available window. A local GP JSON file works offline. Optional updates come from CelesTrak or SatNOGS. If one source is unavailable, Automatic tries the next.
- **Privacy** · No account or GPS required. ORBIT remembers your place only if you ask. Orbit calculations and trace matching run on the Mac. Automatic downloads are off by default. [Data and privacy](docs/privacy.md)
- **Evidence** · See [how Rewind was tested](docs/verification.md), including the cases where the correct satellite was missing. These are modeled observations. Visibility depends on conditions outdoors.

---

This repository contains the showcase, user guide and credits. The [release](https://github.com/artemoffM8/ORBIT-Observatory/releases/tag/v1.4.0) includes the compiled Mac app and its checksum. Both films were rendered with [version 1.0.0](https://github.com/artemoffM8/ORBIT-Observatory/releases/tag/v1.0.0). The Mac app source stays private. [OrbitTrace](https://github.com/artemoffM8/OrbitTrace) is available separately under the [MIT license](https://github.com/artemoffM8/OrbitTrace/blob/main/LICENSE).

Orbital elements from USSPACECOM / Space-Track.org via CelesTrak. Optional updates from [SatNOGS DB](https://db.satnogs.org/about/) under CC BY-SA 4.0. Lunar maps from NASA GSFC and Arizona State University. [Full credits](credits/Credits.txt) · [SGP4](credits/SGP4-LICENSE.txt) · [Star catalog](credits/D3-Celestial-LICENSE.txt) · [Globe textures](credits/THREE-LICENSE.txt)
