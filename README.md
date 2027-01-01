# SlimOV

Free personal Android trip planner for the whole Netherlands. Train, bus, tram, metro and ferry, with live stop departures and a step-by-step journey view. Dark warm canvas, Liquid Glass cards, one orange accent, animations that can be switched off in Settings. Dutch and English.

- Landing page and APK download: https://gerritishembro.github.io/slimov/
- Source: the source zip linked on the landing page (full Gradle project) and this repository (README, license, landing page)
- License: MIT

## How it works

- **Places, stops and addresses**: Transitous geocoder (`GET /api/v1/geocode`), filtered to the Netherlands. Current location uses Android `LocationManager` with optional location permission.
- **Journey planning**: Transitous MOTIS API (`GET /api/v1/plan`), direct from the app with OkHttp, no backend, no key and no account. The app asks for up to 5 journeys, normalizes the raw response and groups direct connections and duplicates.
- **Live departures**: Transitous `GET /api/v1/stoptimes` for the chosen stop, refreshed every 30 seconds. Shows planned and expected time, platform and delay when the operator supplies realtime data; otherwise "Timetable".
- **Data source**: [Transitous](https://transitous.org/) is a free, open, community-run MOTIS planner that combines open GTFS/GTFS-Realtime feeds (NDOV/OV in Nederland and others) and OpenStreetMap. No 9292 data, no scraped APIs, no paid keys.
- **OVapi**: checked but not used. Its free stop list was incomplete (no stop in Broeksterwâld) and Amsterdam Centraal returned no departures at test time. A small Cloudflare Worker proxy is included in `worker/` as an alternative, but the app does not need it.
- **UI**: Kotlin, Jetpack Compose, single activity, manual back stack, custom Canvas transport icons, custom glass components and custom date/time pickers, bundled Manrope font (OFL). Settings store language and animations in SharedPreferences.

Transitous usage: light personal use, `User-Agent: SlimOV-Android/1.0 (personal, non-commercial; +https://gerritishembro.github.io/slimov/)`, no SLA. Do not use it commercially or heavily.

## What is covered

- Whole Netherlands: any address, stop name or place; current location.
- Multi-operator journeys with departure and arrival times, duration, transfers, walking time and distance, lines, operators, platforms/tracks, intermediate stops, transfer time and tight-transfer warning, delay and cancellations.
- Live stop departures with auto-refresh.
- NL/EN, animations off in Settings, coverage and sources screen inside the app.

## What is not covered

- No prices, tickets or reservations.
- No guarantee that every ferry, neighbourhood bus or international train appears.
- Best-effort availability; Transitous is a volunteer service without SLA.
- Not for commercial use.

## Tested

- Live API tests in `app/src/test/java/nl/slimov/app/ApiClientLiveTest.kt` (5 tests, real network, 1 Jan 2027): Broeksterwâld search, Broeksterwâld → Leeuwarden (5 journeys), Broeksterwâld → Amsterdam (5 journeys, bus 55 → RE1 → IC8 → metro 52), live departures Leeuwarden Busstation, live departures Broeksterwâld Haadwei. The 15:46 run also showed real delay: 15:48 bus 55 to Dokkum, delay 2 minutes.
- Signed release APK installed and run on an Android 15 (API 35) x86_64 emulator, with real network data:
  - English home, search "Broeksterw", choice "Broeksterwâld, Haadwei" → search "Leeuwarden" → place.
  - Results: 15:45–16:42 (bus 55 + 355), 16:09–16:53 (bus 55 + RE1, 1 transfer, 17 min walking), plus more.
  - Detail: walk, bus 55 Qbuzz platform F, 3 intermediate stops expand, transfer 7 min, train RE1 Arriva platform 1 → platform 6b, "On time".
  - Live departures Leeuwarden Busstation: 15:38 bus 72, 15:51 bus 97, etc. with platforms, "Timetable".
  - Settings: Dutch/English switch and animations switch (state persisted; switch drawn orange on, cream off).
  - "Huidige locatie" using emulator GPS, then current location → Amsterdam: 16:05–18:35, 1 transfer, IC8 + metro 52, walking 20 min.
  - Coverage & sources screen in Dutch.
- Release APK verified with `apksigner` (v2 signature valid, signer `CN=SlimOV`); package `nl.slimov.app`, version 1.0.0, minSdk 26.

## Not tested / not seen

- Not installed on a physical Android phone.
- Real delay was seen in the live API test (2 minutes at Broeksterwâld) but not on screen in the emulator; the emulator live view showed "Timetable" and journey cards showed "On time".
- Date/time picker and location permission denial were not exercised in the emulator (permission was granted at install; picker code compiles but no UI run).
- No automated UI/instrumentation tests; no long soak/performance measurement.

## Build

Needs JDK 17, Android SDK 35 with build-tools 35.0.0.

```bash
./gradlew assembleRelease
./gradlew testReleaseUnitTest   # live network tests
```

Release signing reads `keystore.properties` (not in this repository) and `keystore/slimov-release.jks`. Keep both private. Without them, use a debug build for local testing.
