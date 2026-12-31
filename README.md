# Bend keys

A settings extension for the OP-XY on OS 1.2.1. It holds only `extension.json`,
`README.md` and `LICENSE`, and turns on the Open-XY SDK's `bend_keys`
capability. The code is the SDK's, so it does not ship here.

Stock uses `-` for the octave, and Shift with `-` or `+` to transpose the track. Tap
Shift twice and `-`/`+` bend the selected track down and up, as far as its own bend
range. Hold a key to bend, let go to return, and tap Shift twice again to get the
stock keys back. The screen shows `+/- pitch bend activated` or
`+/- pitch bend deactivated`.

Bend mode leaves the keys to stock when another control or Shift is held, and on the
tempo page, so it takes no other job from them. A held keyboard key does not stop a
bend. The latch holds no pitch, so no note stays bent, and a track you leave mid-bend
is cleared at once.

## Use it

Until this extension is in the Open-XY catalog, add it to a build with the SDK's
`pitch-bend` branch:

```sh
git clone --branch pitch-bend https://github.com/thethanx/open-xy.git
python open-xy/sdk.py build --machine <folder> ... --extension <path-to-this-repo> --stock-os <stock os.ldr> --out <dir>
```

The branch is based on `staging` `c03edbc6`. `bend_keys` is a build capability,
so `sdk.py settings apply` cannot add it to an existing image.

## What it needs

The SDK's `bend_keys` capability: the unit
`sdk/platform/opxy-1.2.1/extension/BendLatch.cpp` and its two call sites in
`ExtensionStock.cpp`. It is not in the SDK's `staging` yet; the code is on the
[`pitch-bend` branch](https://github.com/thethanx/open-xy/tree/pitch-bend).
OS 1.2.1 only.

## License

MIT. See [LICENSE](LICENSE).
