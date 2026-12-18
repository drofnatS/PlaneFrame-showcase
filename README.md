# PlaneFrame

**An interactive picture frame for your desk or shelf.** It's a Raspberry Pi 5 with a 7" touchscreen that stands like a photo frame. Most of the time it shows a live map of the planes flying nearby, gliding across the screen as they move. Tap a plane to see what it is and who flies it.

Because it's a touchscreen that's always on, the frame also works as a small home hub. Tap the corner, and the same screen opens apps for everyday things: a plant tracker that learns when each houseplant needs water, and a gym logger that suggests your next weight and reps.

**See it live: [stanstanford.com/planeframe](https://stanstanford.com/planeframe/)** shows what the frame's map is showing now, with stats on the planes it has seen.

Under the frame it's a full-stack project:
- a Python/Flask backend that talks to several outside APIs
- a data pipeline that turns a 600,000-aircraft public database into a fast local lookup
- a touch-first front end sized for the frame's screen
- the Linux setup that lets you plug it in anywhere, so it boots straight into the map and gets onto Wi-Fi with no keyboard

> **About this repository:** this is a showcase of the project. The source code is kept in a private repository, and I'm happy to share it on request: [get in touch through my website](https://stanstanford.com/#contact).

| The flight map | Plants app | Workouts app |
|---|---|---|
| ![Moving the map to a new area and scanning it so its planes appear, then tapping one to see its model and airline](media/map-demo.webp) | ![Opening the plants app and watering a plant](media/plants-demo.webp) | ![Logging a set with a suggested weight](media/workouts-demo.webp) |

*Recorded in a browser at the frame's screen size (800×480), with made-up plant and workout data. Taps are shown as white circles.*

## The flight map

- Planes within about 100 km, from the [OpenSky Network](https://opensky-network.org/) API, refreshed every 30 seconds and animated smoothly between updates rather than jumping.
- **Each plane drawn as its real type** (airliner, widebody, light aircraft, helicopter, glider, balloon…) and named by its model, e.g. *Boeing 787-9 Dreamliner · Virgin Atlantic · VIR156T*. OpenSky's live feed almost never says what type a plane is (in one check, 61 of 66 planes said "unknown"), so every plane is looked up in a local database built from OpenSky's public aircraft records and the ICAO aircraft type list.
- Drag the map and a "Scan this area?" button appears. Where you leave the map is remembered for the next start.
- If planes can't load (a wrong login, OpenSky's daily limit, no connection), a short notice on the map says why, and clears by itself once they're back.

![Map with a plane selected](media/map.webp)

## See it live

Open [stanstanford.com/planeframe](https://stanstanford.com/planeframe/) on a phone or computer. There's nothing to install or sign in to.

- The map moves like the one on the frame, and tapping a plane shows its model, airline, height and speed. You can look around, but only the frame itself can scan a new area.
- Beside the map (below it on a phone) are stats on every plane the frame has scanned: most seen, fastest, closest, highest, rarest type and more. Filter them by today, the last 7 days, private, military, or within 10 miles.
- If the frame is switched off, the page says it's offline and the stats stay up.

### How the data gets there

The Pi sends data out to the website. Nothing connects in to the Pi.

1. The frame fetches planes from OpenSky every 30 seconds, as it does for its own screen.
2. After each fetch, the Pi uploads the planes to the website over HTTPS as a small JSON file. Every 5 minutes it also uploads the stats, one file for each choice of filters, skipping any that haven't changed.
3. A short PHP script on the website checks the upload's secret key against a stored hash. It only accepts a fixed list of file names, and each file is swapped in whole, so a visitor never reads half of one.
4. The page checks for new planes every 10 seconds and moves them smoothly between updates.

Visitors only ever read those files. The Pi isn't open to the internet, and a thousand visitors use no more of the OpenSky allowance than one. Uploads run in the background, so a slow website never holds up the frame's own map.

## Apps on the same screen

The Apps button in the corner opens full-screen apps over the map. The planes keep updating underneath, so the map is current when you go back to it. Each app is built for a small touchscreen first: big buttons, no typing where it can be avoided, and a QR code to use your phone as the keyboard when typing is needed.

### Plants

- Every houseplant, coloured by state: needs water, due tomorrow, fine, or checked and still damp.
- **Learns how often each plant actually needs water.** It starts from a care guide (the [Perenual](https://perenual.com/) API, or a simple Thirsty/Average/Dry choice) and moves towards your own pattern: a weighted average of your last six gaps, newest counted most, blended with the guide until there's enough history.
- "Still damp" pushes the reminder back 3 days and teaches it a longer gap.
- **Seasons:** a plant needs water roughly twice as often in summer as in winter, but a schedule that only learns from you can only stretch, never shrink. So from February to July it asks about 15% early: water then, and it learns the shorter gap; still damp, and it pushes back out. I picked the rule by simulating a year of plants whose water use follows UK daylight. It cut the days a plant sat dry from about 55 to about 25 a year.

| | |
|---|---|
| ![Plant list](media/plants.webp) | ![One plant](media/plant.webp) |

### Workouts

- One set at a time with big buttons, made for a touchscreen in the middle of a workout. "Next set" carries the weight over.
- **Suggests the next weight and reps** from your last dated session and how long ago it was, shown beside the inputs with a "Use" button (never filled in for you). Based on published strength-training research (ACSM progression guidelines; studies on detraining such as Mujika & Padilla 2001, Bosquet et al. 2013 and Ogasawara et al. 2013):
  - *Double progression*: add reps up to the top of the range, then add about 5% weight and drop back to the bottom.
  - Rounded to what you can actually load, since the step size depends on the weight.
  - Two to four weeks off: repeat last time. Longer breaks start lighter, worked out from an estimated one-rep max (Epley formula).
- History with a trend line per exercise.

| | |
|---|---|
| ![A set with a suggestion](media/workout-set.webp) | ![History](media/workout-history.webp) |

## Made to sit on a shelf

A picture frame has no keyboard or mouse, and it gets moved, unplugged and plugged back in. So:
- **It boots straight into the map.** A systemd service runs the server, and a desktop autostart opens Chromium full-screen in kiosk mode once the server answers.
- **Your phone is the keyboard:** screens that need typing show a QR code on the frame; scan it and type on your phone.
- **Wi-Fi setup from a phone:** if the Pi can't get online for 90 seconds (e.g. at a new house), it starts its own hotspot. The touchscreen shows a QR code to join it and another to open a setup page. Pick your Wi-Fi on the phone, and the Pi joins it through NetworkManager. A wrong password brings the hotspot back with the reason. If nobody uses the hotspot for 5 minutes, the Pi tries the saved Wi-Fi again, in case the router was just slow after a power cut.
- **Unplugging it is safe.** Saved data survives the power being pulled mid-save (see the design decisions below).

## How it fits together

```mermaid
flowchart LR
  subgraph Pi["The frame: Raspberry Pi 5"]
    direction TB
    K["Chromium kiosk<br/>(the frame's touchscreen)"] --> F
    F["Flask server<br/>app.py"]
    F --> P["planes.py<br/>OpenSky client"]
    F --> A["aircraft_db.py<br/>SQLite lookup"]
    F --> S["storage.py<br/>JSON files in data/"]
    F --> W["wifisetup.py<br/>nmcli hotspot"]
    F --> C["plantcare.py"]
    F --> PS["planestats.py<br/>SQLite records"]
    F --> WP["webpush.py<br/>uploads"]
    PS --> WP
  end
  Phone["Phone<br/>(QR code)"] --> F
  P --> O[("OpenSky API<br/>OAuth2")]
  WP -->|"planes + stats<br/>(HTTPS, secret key)"| WEB[("Website<br/>receive.php")]
  V["Visitors"] -->|"read only"| WEB
  C --> PE[("Perenual API")]
  C --> WK[("Wikipedia<br/>plant photos")]
  B["Build step<br/>python aircraft_db.py"] -->|"600k aircraft +<br/>ICAO type list"| DB[("data/aircraft.db")]
  A --> DB
```

| Part | What it does |
|---|---|
| `app.py` | Flask server: the pages and a small JSON API (`/api/planes`, `/api/location`, `/api/data/<name>`, `/api/wifi/*`, plant search). |
| `planes.py` | OpenSky login (OAuth2 client credentials), the search box around the map centre, saved location, and plain-English errors for the map. |
| `aircraft_db.py` | Downloads OpenSky's aircraft database and the ICAO type list, builds a 38 MB SQLite file, and turns an aircraft's ID into an icon, model name, airline and registration. |
| `planestats.py` | Records every plane the map fetches in SQLite, one row per visit with its best readings, and works out the stats and filters. |
| `webpush.py` | Uploads the planes and stats to the website in the background. |
| `web/` | The public page and `receive.php`, which checks and saves the uploads. A build script packs them with the frame's own map and stats files, so both look the same. |
| `storage.py` | Saves app data as JSON. |
| `wifisetup.py` | The Wi-Fi setup state machine (searching → hotspot → connecting → connected), with a fake backend for trying it on a PC. |
| `plantcare.py` | Plant search and care baselines from Perenual, photos from Wikipedia, both cached. |
| `static/` | The front end, plain JavaScript and [Leaflet](https://leafletjs.com/). The maths (watering schedule, workout suggestions) lives in its own files so it can be tested. |

### Some decisions
- **Offline aircraft database instead of a live lookup API.** The map shows 50–100 planes every 30 seconds, and free lookup APIs are rate-limited. A one-off 100 MB download gives instant lookups with no limit. The database's manufacturer codes turned out to be unreliable (they credited most Cessna 182s to "Wren"), so names come from the manufacturer name instead.
- **Plain JSON files, not a database, for personal data.** One person, small documents, easy to back up and read. The data folder is gitignored, so updating the Pi with `git pull` never touches it.
- **Built to survive the power being pulled.** A frame on a shelf gets unplugged. Saves go to a temporary file, are flushed to the SD card, then swapped in, and the previous version is kept as a backup. If a file is ever damaged anyway, the app falls back to the backup.
- **Suggestions are shown, never prefilled.** A suggestion you have to accept stops the app quietly deciding for you.
- **Secrets stay out of Git.** API keys live in a gitignored settings file or environment variables.
- **The Pi uploads, rather than visitors connecting in.** A tunnel to the Pi would have been less code, but it would put a home device on the internet and let visitors use up the OpenSky limit.
- **Made for a home network.** There's no login: anyone on the same Wi-Fi can use it, which is what lets a phone act as the keyboard. It isn't meant to be exposed to the internet, which is why the public page is a separate, read-only copy.

## Tests

76 automated tests, run on every push with GitHub Actions: 58 in Python (`unittest`) and 18 in JavaScript (Node's built-in test runner).

- **Server:** saving and backing up data, falling back to the backup when a file is damaged, refusing unknown files and bad input, first-run setup never overwriting real data, clear errors when OpenSky fails.
- **Planes:** filtering OpenSky results, an area with no planes, the search box, where the login comes from (OpenSky itself is faked).
- **Aircraft lookups:** icons and names from a small test database, airline from the callsign, still working with no database.
- **Plane stats:** counting visits, records, distances, every filter and combinations of them, ignoring impossible readings.
- **Web page:** what gets uploaded and when, carrying on after the website fails, and the key never ending up in the page's files.
- **Wi-Fi setup:** the whole connect / wrong password / hotspot flow against a fake NetworkManager.
- **Watering schedule:** learning from gaps, the February–July rule and its edges, and that watering when asked shortens the gap while "Still damp" lengthens it.
- **Workout suggestions:** each progression rule, break lengths, rounding, and no suggestion without a dated session.

## Credits
- Map data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, drawn with [Leaflet](https://leafletjs.com/).
- Live flights and the aircraft database from [The OpenSky Network](https://opensky-network.org/).
- Plant care data from [Perenual](https://perenual.com/), plant photos from Wikipedia.
- Font: [Jost](https://github.com/indestructible-type/Jost) by indestructible type*, under the SIL Open Font Licence.
