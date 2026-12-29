# What we checked

[Gallery](../README.md) · [Release files](https://github.com/artemoffM8/ORBIT-Observatory/releases/tag/v1.4.0) · [Data and privacy](privacy.md)

## Preview build 21

ORBIT 1.4.0 runs in English and Russian on Apple silicon with Metal and macOS 14 or later. A clean Xcode 27.3 build passed the catalog and simulation checks and rendered three Metal frames. The extracted app matched the build byte for byte. Other Mac models and the minimum macOS version have not been independently tested.

The build has an ad hoc signature. It lacks Developer ID signing and Apple notarization, so macOS may block launch after download. Keep system protections enabled. [Apple's guide to downloaded apps](https://support.apple.com/en-us/102445)

The Mac ZIP contains the compiled app and its resources. Compare its SHA-256 digest with the release checksum list to catch corruption. A matching digest alone cannot verify the publisher.

## Rewind under controlled conditions

The previous benchmark generated 1,295 traces from available passes in the bundled catalog. Each trace uses eleven unevenly spaced samples along a 100-second segment, perturbed angles and a midpoint shifted by 37 seconds. The timed search uses a 90-second duration estimate and a two-minute tolerance.

| Question | Observed result |
| --- | ---: |
| Did the timed search rank the generating satellite first? | 1,267 of 1,295 |
| Did the correct candidate appear anywhere in the results? | 1,295 of 1,295 |
| How often did the timed search report ambiguity? | 294 of 1,295 |
| How often did it give a strong match after the true satellite was removed? | 12 of 1,295 |
| How often did a reversed trace receive a strong match? | 0 of 1,295 |

These trials use synthetic observations generated from the same model used for matching. They cannot establish accuracy for real sightings. Missing objects, aircraft, uncertain times and overlapping orbits can all lead to mistakes.

## Other checks

- Build 21 passed 124 XCTest cases with recorded input files, including five new checks for station modules, catalog names and featured events. Offline layout checks covered 30 renders across both languages and two window sizes.
- In version 1.3, navigation checks covered 630 scene transitions. Planner checks covered 273 windows across 13 sites and three skyline profiles.
- **Live downloads** · On 27 December 2026 a CelesTrak Visual request succeeded. Later that day CelesTrak did not respond. Automatic then offered a SatNOGS catalog with 932 objects, and the previous catalog stayed in place until we accepted it. An earlier request for the CelesTrak Active group returned HTTP 403.
- Both silent H.264 films from version 1.0.0 contain 720 frames over 24 seconds at 30 fps. Every frame was decoded and timestamps were checked. Each film has one video track.
- Independent usability testing with first-time observers is still needed.

## Transits and eclipses

We repeated the solar transit search with separate Python code, Skyfield 1.55 and the JPL DE421 ephemeris. For Chamonix on 27 December 2026 it covered all 1,536 satellites in the CelesTrak Active part of the bundled catalog. It found the same 12 crossings as ORBIT, with the whole Sun at least 10° above the horizon. The compared midpoints agree within 0.1 seconds. This checks the calculation. It cannot replace an observation, because errors in the orbit data are larger.

Skyfield also confirmed the maximum of two solar and two lunar eclipses in 2026 and 2027 to within one minute.

## Limits of the model

The display uses orbital propagation and approximate illumination. It has no direct satellite telemetry, live camera feed or weather data. A close approach on the sky chart describes angular separation from the viewer's location. It says nothing about collision risk. Skyline presets, spacecraft models, the size of the transit silhouette and eclipse colors are illustrative.

Use ORBIT for learning and visualization. Never use a simulation to decide when it is safe to look at the Sun. [NASA eclipse safety](https://science.nasa.gov/eclipses/safety/)
