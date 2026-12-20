# Drop steps in odd meter

A settings extension for the OP-XY on OS 1.2.1. It turns on the Open-XY SDK's
`odd_meter` capability, so a project in an odd time signature plays only the
first steps of each 16-step bar.

Stock's sequencer always runs a 16-step bar. With this extension, the project's
time signature sets how many steps each bar plays:

| Time signature | Steps played | Step timing by default |
| --- | --- | --- |
| 3/4 | 12 | sixteenth notes |
| 4/4 | 16 | stock, unchanged |
| 5/4 | 10 | eighth notes |
| 6/8 | 12 | sixteenth notes |
| 7/8 | 14 | sixteenth notes |
| 12/8 | 12 | eighth notes |

The steps after the played count in each 16-step bar are skipped. After the
last played step of a bar, the playback position jumps to step 1 of the next
bar, so each bar plays only its first steps. Notes in dropped steps do not
play. Notes in later bars keep their stock positions. For example, in 3/4 a
note stored at step 13 does not play, and a note stored at step 17 (bar 2,
step 1) plays at the start of bar 2. A multi-bar pattern loops after the last
played step of its last bar.

The change is playback-only: project and pattern bytes stay in stock's
16-step bar layout, and the stock editor and saver are unchanged. The
extension reads the low nibble of byte `0x1f` of the live project header
(stock's getter `8d584418`; time signature enum `0` = 3/4, `1` = 4/4,
`2` = 5/4, `3` = 6/8, `4` = 7/8, `5` = 12/8). The same field is at byte
`0x1c` in a serialized `.xy` image. It does nothing in 4/4 or with an unknown
value.

For 5/4 and 12/8, when a track still has stock's default 1/1 track scale, the
extension uses 1/2 scale so the shortened bar keeps the meter's full duration.
A track scale you set yourself is kept. 3/4, 6/8 and 7/8 use stock's default
sixteenth-note steps.

## Use it

This repository is the extension. Its capability code is an SDK patch against
Open-XY `staging` at commit `6c9b82d01344bd1827b926a1e80a15bec2391b44`:

```sh
git -C open-xy apply <path>/integration/sdk-staging.patch
python open-xy/sdk.py build --machine <folder> ... --extension <path> --stock-os <stock os.ldr> --out <dir>
```

You can also select this folder in the builder's Extensions step after the
patch is in the SDK checkout.

`odd_meter` is a build capability, so `sdk.py settings apply` cannot add it to an
existing image.

## Contents

- `extension.json`: the settings extension, which declares `odd_meter`.
- `integration/sdk-staging.patch`: the SDK capability: the `odd_meter` unit
  (`odd_meter.hpp`, `odd_meter.cpp`), its 9 profile hooks, the profile audit
  (`tooling/odd_meter.py`), the host test (`tests/fixtures/odd_meter.cpp`), and
  the registry, builder, test and documentation lines that register it.

Needs OS 1.2.1 only. The profile hooks match the stock OS 1.2.1 bytes.
