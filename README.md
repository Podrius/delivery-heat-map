# Delivery Heat Map

A free tool that turns your own delivery history into a map: a heat layer of
everywhere you've delivered, numbered pins for each run, and a trophy shelf of
your best runs. It runs entirely in your browser, on your own machine — no
account, no sign-in, no server. It's free software under the GNU General
Public License v3.0 (GPL-3.0).

## Quick start

1. **Open `index.html`** in any modern browser. (Double-click the file, or put
   it on any static web host.) No install.
2. **Import your stops** — paste a list of stop addresses in the "Add a run"
   form, upload a CSV file (format below), or read them from screenshots of
   your stop list.
3. **See your map.** Addresses are geocoded one at a time (about one per
   second — see the FAQ), then your heat map, run list, and trophy shelf
   build themselves. The map has two views — **Pins + heat** and
   **Heat only** — switchable with the buttons above it; your choice is
   remembered.

## Getting your stops out of your own records

The tool takes whatever records you already keep. Two ways in:

### Paste a list

One stop per line, in this format:

```
STREET ADDRESS, CITY, STATE ZIP | type | packages
```

The `type` and `packages` parts are optional — a plain address per line works
fine. Useful types are whatever you write in your own notes (house,
apartments, business…). One special type: mark a stop `pickup-exception` and
it stays in the run list but is left off the map.

Above the paste box you can add what you know about the run: date, run # /
route code, station, block label, pay, block hours, realized $/hr, package
total. None of it is required — but pay + block hours (or a realized $/hr) is
what powers the "best $/hr" trophies, and dates power "longest day" and the
coverage window.

### From screenshots of your stop list

If your stop list lives in screenshots (for example, from your delivery
app), use **Read screenshots** in the "Add a run" section:

1. Pick one or more screenshots. They are read one at a time, on your
   machine — the images are never uploaded anywhere.
2. Wait for the reading to finish. The first time you use this, the reading
   library and its English data download from a CDN (a few megabytes of
   code/data, like the map library), so first use needs a connection.
3. The addresses it finds are placed in the paste box. **Review every line
   before importing — check every house number.** Text reading can misread
   digits, and one wrong digit is the wrong house. Fix anything that looks
   off, then import as usual.

Stop numbers, names, "deliver by" times, statuses and the bag-label
codes printed on each stop row are stripped out automatically; anything
that can't be read as an address simply doesn't come across, and anything
the geocoder can't resolve lands in **Needs fixing** as usual.

### Upload a CSV

If you keep a spreadsheet of past runs, export it as CSV with these columns:

```
date,station,address,packages,pay
```

One row per stop. `pay` is the run's pay — repeat it on every row of the run,
or put it on the first row only. Rows sharing a date and station are grouped
into one run. An optional `hours` column (block hours) lets the trophy shelf
compute $/hr for CSV runs too. Only `address` is truly required.

Addresses that don't resolve land in a **Needs fixing** list — nothing is
silently dropped. Fix the spelling or add the city/state, hit Retry, and the
stop joins the map. It stays in its run list either way.

If some of a run's stop lines are missing their city/state (screenshot
reading can miss a line), the tool looks those stops up using the run's
most common city/state, and it checks every new pin against the rest of
the run: a result that lands far from the run's other stops is treated
as a wrong-city match and sent to **Needs fixing** instead of being
pinned. A bare street name exists in a hundred towns; your run knows
which one you meant.

## Privacy — read this part

- **Your stop addresses are customer addresses.** Run this tool locally, on
  your own machine. Do **not** post raw exports, screenshots showing real
  addresses, or your JSON backup file anywhere public.
- There is no project server and no analytics. Your data is never sent to the
  person who wrote this tool or to anyone else.
- Screenshots you use with **Read screenshots** are processed entirely in
  your browser, on your machine. The image files are never uploaded — the
  reading happens locally, the same as everything else here.
- The only network calls the page makes are: map tiles (Esri World
  Street Map — the tile images come from Esri's public tile service;
  if that source is unreachable, the map falls back to OpenStreetMap
  France tiles), address lookups (Nominatim, OpenStreetMap's geocoder —
  your addresses go to the geocoder, that's how geocoding works), the map
  library file (Leaflet, from a CDN), and — only if you use screenshot
  reading — the text-reading library (Tesseract.js) and its English
  language data, downloaded from a CDN on first use. Those are code/data
  downloads; nothing of yours is sent with them.
- Your data lives in your browser's local storage, on your machine, plus any
  JSON backup you export and keep yourself.

## Saving, exporting, moving your map

- **Export JSON backup** (in the "Your data" section of the page) downloads
  everything — runs, stops, geocoded coordinates, your countdown figure.
  Keep the file private; it contains your stop addresses.
- **Import JSON backup** on any machine restores it all. Already-geocoded
  addresses come back with their coordinates, so there's nothing to re-look-up.
- ⚠️ **If you clear your browser data without exporting first, your map is
  gone.** Local storage is the only copy unless you made a backup. Export
  after any session where you added runs you care about.

## FAQ

**Do I need an account?** No. No sign-in, no server, no sync — by design.

**Where does my data live?** In your browser's local storage on your machine,
and in JSON backups you export. Nowhere else.

**Why is geocoding so slow?** The geocoder (Nominatim) is a free community
service with a fair-use limit of about one request per second, and this tool
respects it. A few hundred stops takes a few minutes. Every result is cached,
so an address is never looked up twice — re-imports and repeat stops are
instant. Heavy users can run their own Nominatim instance and point the
`fetchGeocode` function in `index.html` at it.

**An address won't resolve. Now what?** Check the spelling, add the city and
state (and ZIP if you have it), and retry from the Needs fixing list. Some
rural or brand-new addresses just aren't in OpenStreetMap yet — the stop
still counts in your run list and totals; it's only missing from the map.
Before a stop lands there, the tool retries the lookup on its own: with
the suite or unit part left out of the question it asks the geocoder
(your saved address keeps it — a suite number doesn't change where the
building is), and with just the street name plus city/state. Many suite
and business addresses resolve that way without you touching anything.
A stop can also land in Needs fixing because its lookup matched a
same-named street far from the rest of its run — the tool would rather
ask you than pin the wrong city.

**How accurate is screenshot reading?** Good on clean screenshots, not
perfect. It can misread digits — a 1 for a 7, a 0 for an 8 — and a misread
house number is a wrong house. That's why read addresses are never imported
automatically: they land in the paste box for you to check first. Read every
line, fix what looks off, then import. First use downloads the reading
library and its English data from a CDN (a few megabytes, code and data
only); after that, reading works from the cached copy.

**Does it work offline?** After your addresses are geocoded and cached, your
data, trophies, and city table all work offline. The map tiles need a
connection unless your browser has them cached from earlier viewing.

**Is there a leaderboard / can other drivers see my stops?** No. There is no
multi-driver anything. Your map is yours.

**What does the package countdown need?** Only a number you type yourself:
your career package figure (for example, the total in your driver app) and a
goal. No figure entered, no countdown. Nothing is pre-filled.

## The GPL, in plain English

This tool is free — free to use, free to copy, free to share, free to change.
If you share it, or share a changed version of it, your version has to stay
free and open under this same license (GPL-3.0), with the license included.
Nobody can take this tool, close it up, and sell it as a locked product.
The full legal text is in the `LICENSE` file.

## Files

- `index.html` — the whole tool. One file, no build step, no dependencies to
  install.
- `LICENSE` — the full GNU General Public License v3.0.
- `README.md` — this file.

---

Delivery Heat Map — Copyright (C) 2026 Podrius. Free software under GPL-3.0;
see `LICENSE`. Geocoding by Nominatim / © OpenStreetMap contributors; map
tiles © Esri — Source: Esri, DeLorme, NAVTEQ, USGS, Intermap, iPC, NRCAN,
Esri Japan, METI, Esri China (Hong Kong), Esri (Thailand), TomTom, 2012;
fallback map tiles © OpenStreetMap contributors; map library: Leaflet;
screenshot text reading: Tesseract.js (Apache License 2.0), loaded from a
CDN on first use.
