# A Garmin companion that follows a packraft-go trip on the watch

Researched 2026-12-18 for issue #267. Sources: the Connect IQ developer docs and API reference (checked online and in the locally installed Connect IQ SDK 9.2.0, which ships the same docs and the per-device API files the compiler uses), the Forerunner 255 owner's manual, Garmin's Connect IQ agreement, and this repository's code. **[UNVERIFIED]** marks what could not be confirmed. Nothing was tried on a real watch. Facts and inference are kept apart: inference is labelled.

The target watch is the Forerunner 255 Music: ArcWatchFace's manifest builds for `fr255m` only (`elslander-cedric/ArcWatchFace`, `manifest.xml`).

## Short answer

- **The Forerunner 255 does not expose course navigation to Connect IQ.** `Activity.Info.distanceToNextPoint`, `nameOfNextPoint`, `distanceToDestination` and `offCourseDistance` exist, but their supported-device list leaves out the Forerunner 255, 255S, 265 and 165, while the 955, 965, 970, fēnix 7/8 and Instinct 2 have them. The SDK's device API files agree: these symbols are missing from `fr255.api.debug.xml` and `fr255m.api.debug.xml` and present in `fr955.api.debug.xml`. The FR255's own manual has no "Navigation" data fields either (the FR955's has "Distance To Next", "ETA at Next", "Off Course"). So on this watch, a data field cannot ask the course "how far to the next point".
- **So the field must carry its own copy of the trip.** The simplest way that works offline and needs no server is to build the trip into the data field as a JSON resource and sideload it. Downloading it with `makeWebRequest` also works on the FR255 (API level 5.2) but needs an HTTPS URL to fetch from, which packraft-go doesn't have (ADR 0011).
- **The GPX export is not the right input.** It has modes and days in the waypoint names but no planned times, and Connect IQ has no XML parser. A small JSON made from the save file (`.packraft.json`) plus the pace settings has everything.
- **Proposed first version:** a data field, trip built in, that shows the current mode, the distance along the route to the next put-in, take-out or camp, and minutes ahead of or behind the plan. About 5 days (4 to 7), the main risk being matching GPS to the route on winding rivers.

## 1. Getting a route onto the watch

### What the options are

| Option | How | On the FR255 | Notes |
|---|---|---|---|
| **A. Garmin course from GPX** | Import packraft-go's GPX into Garmin Connect, send it to the watch, "Do Course". | Works natively: course line, map, elevation plot, Virtual Partner ([FR255 manual, Courses](https://www8.garmin.com/manuals/webhelp/GUID-676967A0-1B23-4384-9BC9-76F3D643F1C8/EN-US/GUID-5046014D-7ECC-4D01-9ED3-41E44055F579.html); [Viewing Course Details](https://www8.garmin.com/manuals/webhelp/GUID-676967A0-1B23-4384-9BC9-76F3D643F1C8/EN-US/GUID-63B647CE-1409-4BE9-8A8B-33EFEFCBF255.html)). | **A data field can't read it on the FR255** (see below). On watches that expose it, a field gets only the next point's name and distance, not the line. |
| **B. Download with `Communications.makeWebRequest`** | The field (or its background service) fetches a JSON from an HTTPS URL through the phone. | Allowed: Communications is open to foreground data fields since API 5.0.0 ([Communications](https://developer.garmin.com/connect-iq/api-docs/Toybox/Communications.html); [App Types](https://developer.garmin.com/connect-iq/connect-iq-basics/app-types/)), and the FR255 is API level 5.2 (SDK `Devices/fr255/compiler.json`, `deviceGroup`). | Needs a URL. packraft-go has no backend (ADR 0011), so the trip would have to be put somewhere first. Needs the phone or Wi-Fi at download time ([makeWebRequest](https://developer.garmin.com/connect-iq/api-docs/Toybox/Communications.html#makeWebRequest-instance_function)). The BLE link is slow, "generally between 400 and 800 bytes/s" (SDK FAQ, "How do I communicate with REST services?"), so a 30 KB trip takes about a minute. Errors exist for responses too large or out of memory (`NETWORK_RESPONSE_TOO_LARGE` -402, `NETWORK_RESPONSE_OUT_OF_MEMORY` -403, same page). |
| **B2. Download a FIT/GPX course with `makeWebRequest`** | `:responseType => HTTP_RESPONSE_CONTENT_TYPE_FIT` or `_GPX`: the system parses the file and stores it as a course; the app gets a `PersistedContent` iterator and can launch it with `System.exitTo(course.toIntent())` ([Downloading Content](https://developer.garmin.com/connect-iq/core-topics/downloading-content/); [PersistedContent](https://developer.garmin.com/connect-iq/api-docs/Toybox/PersistedContent.html)). | `getAppCourses` is in the FR255 API file. "Fitness and Edge devices will support .FIT format. Outdoor devices will support .GPX format" (PersistedContent overview), so the FR255 would need FIT **[UNVERIFIED which one it takes]**. | Replaces the Garmin Connect import step, but still leaves the field unable to read the course on the FR255. Not useful for v1. |
| **C. Store on the watch** | Either a JSON resource built into the app, or data saved with `Application.Storage`. | Both available to data fields ([App Types](https://developer.garmin.com/connect-iq/connect-iq-basics/app-types/), module table). | A JSON resource is "loaded on demand at runtime" and can be a separate `.json` file ([Resources, JSON Data](https://developer.garmin.com/connect-iq/core-topics/resources/); SDK sample `JsonDataResources`). Storage values are "limited to 32 KB in size" and the total "can vary between devices" ([Storage](https://developer.garmin.com/connect-iq/api-docs/Toybox/Application/Storage.html)). |
| **C2. App settings** | Paste the trip (or a URL) into a string setting in the Garmin Connect app. | Settings are how data fields, which "have no way to receive user input", get configured ([Properties and App Settings](https://developer.garmin.com/connect-iq/core-topics/properties-and-app-settings/)). | Only for apps installed from the store, including a private **beta app** ([Beta Apps](https://developer.garmin.com/connect-iq/core-topics/beta-apps/)). Sideloaded apps can't use Connect settings (forum report, [Garmin forums](https://forums.garmin.com/developer/connect-iq/f/discussion/429848/solved-settings-connect-iq-app-for-sideloaded-app---is-this-possible)) **[UNVERIFIED in official docs]**. Maximum string length of a setting: not documented **[UNVERIFIED]**; `maxLength` is optional and set by the developer. |

### What a data field can read from a Garmin course

On watches that support them, `Activity.Info` gives a field `distanceToNextPoint`, `nameOfNextPoint`, `distanceToDestination`, `elevationAtNextPoint` and `offCourseDistance`, all since API 2.1.0 ([Activity.Info](https://developer.garmin.com/connect-iq/api-docs/Toybox/Activity/Info.html)). There is no API to read the course line itself or the list of points **[UNVERIFIED: none found in `Activity`, `PersistedContent` or `Position`]**.

**On the Forerunner 255 these fields don't exist.** Checked three ways:

1. The API reference's "Supported Devices" list for each of these fields has the Forerunner 935, 945, 955, 965 and 970 but no 255, 255S, 265 or 165 ([Activity.Info](https://developer.garmin.com/connect-iq/api-docs/Toybox/Activity/Info.html), `distanceToNextPoint`).
2. The SDK 9.2.0 device API files: `fr255`, `fr255m`, `fr265` and `fr165` have `elapsedDistance`, `currentLocation`, `timerTime`, `getAppCourses` and `makeWebRequest`, but none of the four navigation fields. `fr955`, `fr965`, `fr970`, `fenix7` and `instinct2` have all of them.
3. The FR255 manual's data field list has no navigation group ([FR255 Data Fields](https://www8.garmin.com/manuals/webhelp/GUID-676967A0-1B23-4384-9BC9-76F3D643F1C8/EN-US/GUID-73BCE454-042E-420D-96A4-9DBA46626CD4.html)), while the FR955's has "Distance To Next", "ETA at Next" and "Off Course" ([FR955 Data Fields](https://www8.garmin.com/manuals/webhelp/GUID-9D99A9D4-467A-4F1A-A0EA-023184FEA3DD/EN-US/GUID-73BCE454-042E-420D-96A4-9DBA46626CD4.html)).

### Memory and size limits

From the SDK 9.2.0 device files (`Devices/<id>/compiler.json`, `appTypes[].memoryLimit`); Garmin lists devices at [Compatible Devices](https://developer.garmin.com/connect-iq/compatible-devices/):

| Watch | Data field | Device app | Background | Watch face |
|---|---|---|---|---|
| Forerunner 255 / 255S (incl. Music) | 256 KB | 512 KB | 64 KB | 128 KB |
| Forerunner 265, 955, 965, fēnix 7 | 256 KB | 768 KB | 64 KB | 128 KB |
| Forerunner 165 | 256 KB | 768 KB | 64 KB | 128 KB |
| fēnix 8 Solar 51 mm | 128 KB | 768 KB | 64 KB | 128 KB |
| Instinct 2 | 32 KB | 96 KB | 32 KB | 64 KB |

Other limits: one Storage value at most 32 KB, total store size per device not published ([Storage](https://developer.garmin.com/connect-iq/api-docs/Toybox/Application/Storage.html)). `compute()` runs once per second ([DataField](https://developer.garmin.com/connect-iq/api-docs/Toybox/WatchUi/DataField.html)).

**How big a trip is** (inference, from this repo's recorded BRouter answers): `hiking-success.geojson` has 159 points over 3.2 km (about 50 per km), `river-success.geojson` 135 points over 5.9 km (about 23 per km). A 60 km three-day trip is roughly 2,000 to 3,000 routed points. Simplified to about one point per 50 m, or with a 10 to 20 m line-simplification tolerance, it is a few hundred to about 1,200 points. At three numbers each (lat, lon, distance along the route) that fits comfortably in 256 KB. The exact memory cost per array element in Monkey C wasn't checked **[UNVERIFIED]**; the simulator's memory view will tell.

## 2. Telling hike from paddle, and where the put-ins, take-outs and camps are

**What the trip has** (repo): each leg has a `mode` of `"hike"` or `"paddle"` and, once routed, its geometry with elevations (`src/core/trip.ts`, `src/core/router.ts`). Camps are point indices (`Trip.camps`). Put-ins and take-outs are derived, not stored: `putInsAndTakeOuts(trip)` finds every point where paddle starts or stops (`src/core/trip.ts`). Sections split at mode changes and camps (`src/core/sections.ts`). Planned times come from `summarise(trip, pace)`: Naismith scaled by `paceFactor` for hike legs, distance over `paddleSpeedKmh` for paddle legs (`src/core/summarise.ts`, ADR 0009). The pace settings are stored apart from the trip (`packraft-go.settings`, `src/core/settings.ts`), so a save file alone doesn't give the planner's times.

**What the GPX export has** (repo): the issue describes "one track per leg, camps as waypoints", but that was ADR 0021. Today's export (ADR 0037, `src/core/gpx.ts`) is **one track and one waypoint where each section starts, plus "End"**, named `<n> – <mode>` or `<n> – Day <d> – <mode>`. So modes and days are there, as text in names. Planned times are not. Put-ins and take-outs are implicit (a paddle section after a hike section), and a camp is implicit (the day number goes up).

**What the watch can do with it:**
- On the FR255 the field can't read the course at all (section 1), so the GPX waypoints don't reach it.
- On watches that expose `nameOfNextPoint`, a field could parse "3 – Day 1 – paddle" to learn the next section's mode. Getting the current mode that way means remembering the previous name, which breaks if the field starts mid-course. And Garmin Connect's GPX import is not reliable for course points: forum reports say waypoints away from the line are dropped and imported points get no distance ([Garmin forums](https://forums.garmin.com/apps-software/mobile-apps-web/f/garmin-connect-web/437595/garmin-connect---frustration-with-course-points/2037839)) **[UNVERIFIED with packraft-go's file; ADR 0037 also says this wasn't checked on a device]**.
- Connect IQ has no XML module ([App Types](https://developer.garmin.com/connect-iq/connect-iq-basics/app-types/), module table), so parsing GPX on the watch would mean writing a parser.

**Answer: yes, the watch needs its own data, a separate JSON, not a richer GPX.** No change to the GPX export is needed for v1. The JSON, per trip:

```json
{
  "v": 1,
  "name": "Ourthe weekend",
  "line": [[50.2512, 5.6231, 0], [50.2508, 5.6244, 105], "…lat, lon, metres along the route"],
  "sections": [
    { "mode": "hike", "day": 1, "startM": 0, "endM": 4200, "planStartS": 0, "planEndS": 3500 },
    { "mode": "paddle", "day": 1, "startM": 4200, "endM": 15800, "planStartS": 3500, "planEndS": 11900 }
  ],
  "points": [
    { "kind": "put-in", "atM": 4200 },
    { "kind": "take-out", "atM": 15800 },
    { "kind": "camp", "atM": 15800 }
  ]
}
```

Times are seconds from the start of the section's day. All of it can be computed by the existing pure core: `tripSections`, `putInsAndTakeOuts`, `Trip.camps`, `summarise` (inference).

## 3. Can a data field compute "distance to next point" and "ahead/behind plan"?

**Inputs available on the FR255** (all in its API file): `currentLocation` (needs the Positioning permission), `elapsedDistance`, `timerTime` and `elapsedTime` ([Activity.Info](https://developer.garmin.com/connect-iq/api-docs/Toybox/Activity/Info.html)). No distance along the course (section 1).

**Distance to next point (inference):** each second, snap `currentLocation` onto the trip line, searching only a window around the last match so a river that loops back on itself can't make the position jump. That gives the position along the route, `s` metres. Distance to the next put-in, take-out or camp is that point's `atM` minus `s`. Current mode is the mode of the section containing `s`. `elapsedDistance` alone is not enough: it starts at zero with every recording, includes detours and GPS noise, and doesn't know where on the route you started.

**Ahead/behind plan (inference):** planned time at a position, `T(s)`, interpolated by distance within each section. When the recording starts, remember the start position `s0`. Then ahead/behind = `(T(s) − T(s0)) − timerTime`; positive means ahead. Using `timerTime` (paused time excluded) fits packraft-go's estimates, which have no breaks in them (ADR 0009) **[UNVERIFIED that auto-pause behaves well on water]**. Anchoring at `s0` means it works for one recording per day, or a new recording at each put-in, and after the field restarts.

**What Garmin's own course navigation already gives on the FR255:** the course line and map, "Do Course" and "Do Course in Reverse", an elevation plot, PacePro pace bands, and a Virtual Partner to race against ([Courses](https://www8.garmin.com/manuals/webhelp/GUID-676967A0-1B23-4384-9BC9-76F3D643F1C8/EN-US/GUID-5046014D-7ECC-4D01-9ED3-41E44055F579.html); [Viewing Course Details](https://www8.garmin.com/manuals/webhelp/GUID-676967A0-1B23-4384-9BC9-76F3D643F1C8/EN-US/GUID-63B647CE-1409-4BE9-8A8B-33EFEFCBF255.html)). PacePro's fields are "Running" only ([Data Fields](https://www8.garmin.com/manuals/webhelp/GUID-676967A0-1B23-4384-9BC9-76F3D643F1C8/EN-US/GUID-73BCE454-042E-420D-96A4-9DBA46626CD4.html)). There is no "Distance To Next" or "ETA at Next" field on the 255. A forum user reports the course's position arrow follows the timestamps in a FIT course ([Garmin forums](https://forums.garmin.com/developer/fit-sdk/f/discussion/431830/course-fit-file-questions/2014566)) **[UNVERIFIED]**; packraft-go's GPX has no times, so the native Virtual Partner can't follow the plan's different hike and paddle speeds.

**What the field adds:** the current mode, distance to the next put-in, take-out or camp along the route, and ahead/behind against packraft-go's own estimates, mode by mode. None of these exist natively on the FR255. On a 955 or fēnix the native "Distance To Next" covers part of the second item, if the course points import.

## 4. Which app type, and fitting next to ArcWatchFace

**Data field.** It runs inside Garmin's own activity, so the watch keeps recording GPS, heart rate and the FIT file, and the native course can run at the same time (the course for the map and off-course warning, the field for the trip). Data fields get `Activity.Info` once per second ([App Types](https://developer.garmin.com/connect-iq/connect-iq-basics/app-types/); [DataField](https://developer.garmin.com/connect-iq/api-docs/Toybox/WatchUi/DataField.html)).

- **Device app**: would have to record the activity itself with `ActivityRecording` and loses the native course screens. It can start a course with `System.exitTo(intent)`, but that ends the app ([Intents](https://developer.garmin.com/connect-iq/core-topics/intents/)). More work for less.
- **Widget / glance**: fine for a "today's plan" view before you start, but not shown during an activity. Later, not v1.
- **Watch face**: can't use GPS ("They cannot access the compass, GPS, or other sensors", [App Types](https://developer.garmin.com/connect-iq/connect-iq-basics/app-types/)), so ArcWatchFace can't show trip progress.

Use a full `DataField` rather than `SimpleDataField`, to show three values (mode and next point, distance, ahead/behind) in one big field; it must handle every layout size ([App Types](https://developer.garmin.com/connect-iq/connect-iq-basics/app-types/)). The field has to be added to each activity profile used (for example Hike and a paddling profile) **[UNVERIFIED which paddling profiles the FR255 has]**.

**Next to ArcWatchFace:**
- **Developer key: shared.** The compiler signs with one RSA 4096-bit developer key; the same key must sign later updates of a store app ([Getting Started](https://developer.garmin.com/connect-iq/connect-iq-basics/getting-started/); [Security](https://developer.garmin.com/connect-iq/core-topics/security/)). Nothing stops one key from signing several apps (inference; the docs speak of "the key you use to sign app packages").
- **Project: separate.** A manifest declares one application of one type (ArcWatchFace: `type="watchface"`), so the field is its own project and app id.
- **Code: little to share.** The watch face draws arcs and time; the field does route maths. Monkey Barrels can share code between projects ([Shareable Libraries](https://developer.garmin.com/connect-iq/core-topics/shareable-libraries/)), but that's not worth it for v1.
- **Install: sideload for personal use.** Build a PRG and copy it to `GARMIN/APPS` over USB (SDK docs, "Your First App", Side Loading). The store or a private beta is only needed for app settings (section 1). The Connect IQ agreement ([agreement](https://developer.garmin.com/downloads/connect-iq/sdks/agreement.html)) governs the SDK and the store. Nothing in it stood out against a personal, free data field, but it wasn't read in full **[UNVERIFIED]**.

## 5. Proposed first version

### Scope

A Connect IQ **data field for the Forerunner 255 / 255 Music**, one trip built in, showing during an activity:

1. **Mode**: Hike or Paddle, from the section you're in.
2. **Next point**: "Put-in 2.3 km", "Take-out 850 m" or "Camp 4.1 km", along the route.
3. **Plan**: "+12 min" ahead or "−8 min" behind, since the recording started.
4. "Off route" instead of 2 and 3 when you're more than a set distance (say 150 m) from the line.

### Architecture

```
packraft-go (browser)           converter (Node, offline)          watch
  Save file (.packraft.json) ─┐
  pace settings (2 numbers) ──┴─> trip-watch.json ──> built into the data field
                                  (line, sections,     as a JSON resource ──> sideloaded PRG
                                   points, times)
```

- **Converter**: a Node script that reads a save file and the two pace settings and writes the JSON in section 2. It reuses `tripSections`, `putInsAndTakeOuts` and `summarise` from `src/core/` so the times match the planner exactly, and simplifies the line. Where it lives is the owner's call: `scripts/` in this repo (no app code changes, like the other manual scripts), or the watch repo with a copy of the maths. Recommendation: `scripts/` here, to reuse the core.
- **Data field** (new Monkey C project, own repo, same developer key): loads the JSON resource, snaps the position to the line each second (windowed search), and draws the three values.
- **Testing**: the simulator can replay a recorded FIT file through a data field (Simulation > FIT Data > Playback File, [App Types](https://developer.garmin.com/connect-iq/connect-iq-basics/app-types/)); then a short walk and paddle with the real watch.

### Left out of v1

- Downloading trips (`makeWebRequest` from a URL), app settings, and the store or beta listing. All need hosting or a store listing; v1 rebuilds and sideloads the field per trip.
- Any change to packraft-go's app or GPX export. A "watch file" export button could come later, once the format has proved itself.
- Other watches. The 255 has 256 KB for data fields, the Instinct 2 only 32 KB.
- Alerts when nearing a put-in (vibrate or tone) **[UNVERIFIED that `Attention` works in data fields; its row in the App Types table is ambiguous]**.
- Access status, flows or SPW incidents on the watch.
- A FIT course export with course points and planned timestamps, which might make the native course follow the plan on every watch. Worth its own research.

### Size

About **5 days** (range 4 to 7):

| Part | Days |
|---|---|
| Converter script with tests (save file + pace → watch JSON, line simplification) | 1 |
| Data field: load resource, windowed snapping, mode / next point / ahead-behind, off route | 2 |
| Layouts for the FR255's field sizes, simulator tests with FIT playback | 1 |
| Trying it outside (walk + paddle), fixes | 1 to 2 |

### Main risks

1. **Snapping on rivers**: meanders, braids and loops close to each other can pull the position to the wrong part of the line. The windowed search handles most of it; a start in the middle of the trip needs a wider first search.
2. **API facts from docs, not a device**: the missing navigation fields on the FR255 come from the API reference, the SDK device files and the manual, which all agree, but no code ran on the watch.
3. **Per-trip rebuild and sideload**: fine for the owner, not for anyone else. Changing that means hosting trips or a store listing, which touches ADRs 0011 and 0012.
4. **Plan times have no breaks**: ahead/behind will drift "behind" over a long day unless the recording is paused at breaks. Showing it per section instead of per recording is a possible fix.
5. **Memory**: comfortable for typical trips at 256 KB, but unmeasured; a very long trip may need a coarser line.
