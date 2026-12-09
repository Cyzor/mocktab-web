# mocktab-web

Source for [mocktab.org](https://mocktab.org), the website for **MockTab**, a Mac driver that revives discontinued Wacom tablets.

Plain HTML/CSS, no build step. Push to `main` and GitHub Pages serves it.

## Layout

```
index.html         Landing page
guide.html         User guide
configuration.html App-compatibility reference
hardware.html      Supported tablets matrix
notes/index.html   Project notes
css/style.css      Styles
images/ui/         UI screenshots (light + dark variants)
images/config/     App-compatibility reference shots
CNAME              mocktab.org
robots.txt         Crawl directives
sitemap.xml        Sitemap for search engines
```

## Hardware list

The device tables in `hardware.html` come from TabletKit's `registry.json`.
Edit the prose around them by hand. For the tables, edit
`tools/hardware/devices.json` and run:

```sh
tools/hardware/build.py
```

`devices.json` places each device in a table and holds what the registry
lacks: year, order within that year, and any wording or status that differs
from the registry. A stored status is a minimum, so a later registry upgrade
still shows. The script lists new registry devices that have no table rather
than guessing. `--check` exits 1 if the page is out of date.

Each family heading carries a tablet glyph. `families` in `devices.json`
names the model each one draws. `tools/hardware/glyphs/export.sh` draws them
with the app's own figure code (it needs `../mocktab-app` and Swift), and
`build.py` then copies them into the page. Rerun both after a family pick
or the app's figure code changes.

By default the script reads `../mocktab-app/TabletKit/registry.json`. Pass
`--registry` to use another copy.

A row that lists several connections, such as USB and Bluetooth, shows the
best status among its product IDs. Each Likely works or Untested mark links
to the app repo's Tablet report form, which opens already naming the model.

### Tablet reports

Owners report through the Tablet report form (label `tablet-report`). For
each report:

1. Read the capture. If it shows the tablet working, raise pen position and
   pressure to `.hardware` with `.testerHardware` in TabletKit's evidence
   tables, along with anything else the owner confirmed, and set the row's
   confidence to `.verified`.
2. In TabletKit, run `swift test` and `swift run registry-export`.
3. Run `tools/hardware/build.py` here.
4. Close the issue with thanks, and credit the owner by handle in the next
   release notes.
5. If something didn't work, turn the report into a bug or device support
   issue instead of closing it.

Promote quickly, so owners see their report change the page.

## App repo

The driver itself lives in [tablet-driver](https://github.com/Cyzor/tablet-driver).
