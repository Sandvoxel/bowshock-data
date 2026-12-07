# bowshock-data

Data bundled into [Bowshock](https://github.com/Sandvoxel/bowshock), checked out there as a git submodule at `data/`. All of it is
text you can edit and diff; there is no binary here. The app repo's build turns the motor and parts data into packed `.bin` files
in Cargo's build folder and compiles them in; the builder items and the presets are read from the files as they are. The app repo
pins the commit it builds with.

```
motors/SOURCE.toml                 source, attribution, snapshot date of the motor catalogue
motors/<maker>/<designation>.eng   one motor's RASP header and thrust curve
motors/<maker>/<designation>.toml  the same motor's sidecar: id, ThrustCurve listing, shop offers
parts/SOURCE.toml                  generated = when the parts snapshot was built
parts/<vendor>.jsonl               one vendor's parts, one JSON row per line, sorted by id
builder/items.toml                 the parts bin's tiles, by category
sites/<country>/<region>.toml      launch sites of one state or province (`us/ca.toml`, `ca/on.toml`)
presets/*.json                     the parts bin's built-in presets
```

| Path | What | Source |
|---|---|---|
| `motors/` | Every ThrustCurve.org motor with a data file: curve, masses, sizes, listing and the shops' offers | Motor data courtesy of [ThrustCurve.org](https://www.thrustcurve.org/); offers from the parts pipeline |
| `parts/` | Parts catalogue for Parts mode: vendor products (tubes, nose cones, rings, hardware…) with sizes and prices | Vendor store listings, via the parts catalog pipeline |
| `builder/items.toml` | Every tile of the parts bin: name, search aliases, default part | Written by hand |
| `sites/` | Launch sites the Simulate Site picker offers: coordinate, elevation, organiser, sources, waiver | Each organiser's own pages, listed per site |
| `presets/` | Saved assemblies the parts bin adds in one click (a fin can, a motor mount) | Written by hand, or saved from the app and copied here |

## Motors

`<maker>/<designation>.eng` is RASP text. The header line is `designation diameter_mm length_mm delays propellant_kg total_kg
maker`, delays being `4-7-10` seconds or `P` for a plugged motor; the curve is `time_s thrust_N` pairs. A `; APPROXIMATED` comment
marks a hand-entered curve. Numbers carry as many digits as the packed catalogue keeps (an `f32`), so the packed file is exactly
what was written. File names are the maker and the designation with anything but letters, digits and `-.+` replaced by `_`;
motors whose names collide all take their ThrustCurve motorId as a suffix (`F27R_L-5f42….eng`). The true designation is in the
header.

`<designation>.toml` is what the header cannot carry:

```toml
id = "tc:5f4294d200023100000002e3"      # the app's id for the motor: tc: and the ThrustCurve motorId
approximated = true                     # optional, the curve was hand-entered
simfile_id = "…"                        # ThrustCurve's listing: data file, maker's full name, common name, SU / reload / hybrid,
manufacturer_name = "AeroTech"          # certifying body, availability (regular / occasional / OOP), data source (cert / mfr / user),
common_name = "D10"                     # reload case, propellant, listed impulse / average thrust / burn time, update date
…
[[offers]]                              # where shops sell it, one table per listing
vendor = "wildman"
url = "https://…"
price_usd = 39.49                       # per purchase, optional
pack_qty = 2                            # motors per purchase, left out for one
available = true                        # in stock, optional
fetched = "2026-12-06T18:21:34+00:00"
```

`SOURCE.toml` holds the catalogue's `source`, `attribution` (the credit line the app shows) and `snapshot` (`YYYY-MM-DD`).

## Parts

`<vendor>.jsonl` holds the rows of the catalog pipeline's `catalog.json` (its `SCHEMA.md` describes the fields) for one vendor,
sorted by id; every row names its file's vendor. Rows of these categories are kept: body tubes, motor tubes, nose cones,
transitions, couplers, centering rings, bulkheads, fin sets, parachutes, drogues, streamers, shock cord, sheet stock, recovery
hardware, rail buttons, launch lugs, altimeters, trackers, motor retainers, chute protectors, deployment bags, thrust plates,
motor adapters, avionics bays and other electronics. Kits, tools, fin cans, motor hardware and anything unclassified are dropped.
Motor rows are not parts: they are the `[[offers]]` of the motor each one names (see below).

## Builder items

`builder/items.toml` lists the parts bin's tiles in the order the bin shows them, under `[[airframe]]`, `[[fins]]`,
`[[internal]]`, `[[recovery]]` and `[[mass]]`. A tile has a `name`, optional `aliases` (extra search words) and its default part
as `axial`, `radial` or `internal`, in the model's serde form: the one presets and `.bowshock` files use (an enum is a table keyed
by its variant, a left-out optional value is none). Lengths are metres and masses kilograms. Four tiles are placed by the app's
own code and found by name: `Avionics bay`, `Bulkhead / ring`, `Tube coupler` and `Pod / strap-on`; keep those names. The app
tests parse the file, so a bad edit fails `cargo test -p bowshock-build`.

## Launch sites

`sites/<country>/<region>.toml` holds the sites of one country's state or province: the folder is the lower-case country code
(`us`, `ca`) and the file the lower-case region code (`al.toml`); the app knows the names of those codes and rejects others. The
region comes from the path, not the file. Each site is a `[[site]]` table:

```toml
[[site]]
name = "SEARS, Samson (AL)"             # the pick-list name
organiser = "SouthEast Alabama Rocketry Society (NAR Section 572)"
latitude = 31.12078                     # degrees, north positive
longitude = -86.08381                   # degrees, east positive
altitude = 43                           # metres above sea level
marks = "the club's Google Maps pin…"   # what the coordinate is (the pad, the range head, a gate)
sources = ["https://…", "https://…"]    # at least one page the values come from
checked = "2026-12-06"                  # the day they were last checked against the sources
waiver_ft = 9800                        # optional: the waiver's ceiling, feet AGL unless waiver_note says otherwise
waiver_note = "…"                       # optional: days, windows, MSL
note = "…"                              # optional: anything else a flier should know
```

The picker lists sites grouped by country then state or province, by name within a group, and searches name, organiser and region.
The app tests parse every file: names must be unique, the coordinates in range and every site must have a source, so a bad edit
fails `cargo test -p bowshock-simulate`.

## Presets

Every `presets/*.json` is a preset, listed in file-name order. A preset has a `name`, its `axial` parts and the `radials` and
`internals` on them; the app's user presets (saved from the parts bin) have the same form, so a good one can be copied here.

## Editing and regenerating

Edit a file and rebuild: Cargo reruns the pack step of the crate that reads that folder, and a malformed file fails the build with
its path and line. From the app repo:

```sh
# motors: refresh from ThrustCurve.org (a few minutes). Changed motors change their files, motors no longer listed lose them,
# and the shops' offers stay.
cargo run --release -p bowshock-motors --features thrustcurve --bin tc_catalog -- data/motors

# parts and offers: split the parts pipeline's catalog.json (kept rows per vendor, motor rows as offers, a report of what matched)
cargo run -p bowshock-parts --bin split_catalog -- <catalog.json> data

# the packed files the build embeds, written to a path for other uses
cargo run -p bowshock-motors --bin pack_motors -- data/motors out/thrustcurve.bin
cargo run -p bowshock-parts --bin pack_parts -- data/parts out/parts.bin
```

`split_catalog` matches a motor row to a motor by the shop's title, read the way the app's motor search reads a query: the title
must name the motor's designation, and fit the diameter the row states. A title that names the maker picks that maker's motor;
else the shop's own maker (`aerotech`, `estes` and `pro38` sell their own motors only); else the motor must be the only maker's
with that name. Rows that match no motor are listed in the report and dropped.

Commit here and push, then commit the new submodule pointer in the app repo.
