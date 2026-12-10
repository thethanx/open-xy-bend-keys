# Bend keys

A settings extension for the OP-XY on OS 1.2.1: only `extension.json`, declaring
the Open-XY SDK's `bend_keys` capability. It links no code of its own. The
capability's code is the SDK's `bend_latch` unit, so it lives in one place: the
SDK.

Stock: `-` alone changes the octave, and Shift with `+` or `-` transposes the
track. With this extension, tap Shift twice: `-` and `+` become a momentary pitch
bend of the selected track, down and up, as far as the track's own bend range.
Hold a key to bend, let go to return, and tap Shift twice again to give the keys
back to stock. Each change shows `+/- pitch bend activated` or
`+/- pitch bend deactivated` in the middle of the screen.

Bend mode takes a press only when no other control and no Shift is held: with the
1-4 BAR button down, `-` and `+` keep the bar count, and with Shift down they go
to stock's own shifted handler. Stock's tempo page keeps `-` and `+` too: there
they change the tempo, and that is also Metronome's own job with them. A keyboard
key held down does not stop a bend.

The bend is stock's own: the keys call the entry stock's strip dispatch calls,
so the track's bend range applies and the voices of any engine move, on any kind
of track. The latch stores no pitch, so no note is left bent, and a track you
leave mid-bend is cleared at once.

## Use it

Select it in the builder's Extensions step, or build it into firmware beside your
machines:

```sh
python ../open-xy/sdk.py build --machine <folder> ... --extension . --stock-os <stock os.ldr> --out <dir>
```

`bend_keys` is a build capability, so `sdk.py settings apply` can't add it to an
existing image.

## What it needs

The SDK's `bend_keys` capability: the unit `sdk/platform/opxy-1.2.1/bend_latch.cpp`
and its two sites in `sdk/platform/opxy-1.2.1/extension_stock.cpp`. Without that
unit the build answers both sites 0 and nothing is taken. `bend_keys` is not in
the SDK's `staging` yet; it comes with the bend keys pull request
(`https://github.com/etcetc000/open-xy/compare/staging...thethanx:pitch-bend?expand=1`).
OS 1.2.1 only.

## Files

- `extension.json`: its ID, the builder's row and details panel, and the one
  capability it turns on.
- `README.md`: this text.
- `LICENSE`: MIT, as the SDK's.

A settings extension has no `extension.cpp` and no tests.
