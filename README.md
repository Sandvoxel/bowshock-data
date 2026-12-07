# bowshock-data

Bundled data for [Bowshock](https://github.com/Sandvoxel/bowshock), checked out as a git submodule at
`crates/bowshock-motors/data`.

- `thrustcurve.bin` — the motor catalogue: every ThrustCurve.org motor with a data file, in Bowshock's `BSMOTORS` format
  (CBOR, deflated). Motor data courtesy of [ThrustCurve.org](https://www.thrustcurve.org/).

Regenerate from the app repo:

```
cargo run --release -p bowshock-motors --features thrustcurve --bin tc_catalog
```

then commit here and bump the submodule in the app repo.
