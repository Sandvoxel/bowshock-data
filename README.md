# bowshock-data

Data bundled into [Bowshock](https://github.com/Sandvoxel/bowshock), checked out there as a git submodule at `data/`.
Each file is compiled into the app with `include_bytes!`; the app repo pins the commit it builds with.

| Path | What | Format | Source |
|---|---|---|---|
| `motors/thrustcurve.bin` | Motor catalogue: every ThrustCurve.org motor with a data file, its curve and metadata | `BSMOTORS` (CBOR, deflated) | Motor data courtesy of [ThrustCurve.org](https://www.thrustcurve.org/) |
| `parts/parts.bin` | Parts catalogue for Parts mode: vendor products (tubes, nose cones, rings, hardware…) with sizes and prices | `BSPARTS` | Vendor store listings, via the parts catalog pipeline |

## Updating

From the app repo:

```
# motors
cargo run --release -p bowshock-motors --features thrustcurve --bin tc_catalog
# parts
cargo run -p bowshock-parts --bin parts_catalog -- <catalog.json> data/parts/parts.bin
```

Both write into `data/`. Commit here, push, then commit the new submodule pointer in the app repo.
