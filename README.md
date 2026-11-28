# Compander

> **AI-assisted project.** This codebase was created with [Claude](https://claude.com/claude-code)
> (Anthropic), directed and reviewed by a human author. The signal model is
> verified numerically by an offline harness that drives the real plugin class:
> it checks the compander's round trip against its own algebra, checks the
> parallel envelope detector against a strictly serial implementation of the same
> law, and proves the effect acts along the scan and not across it (see
> [Status](#status)). The FFGL build has been **loaded into Resolume Arena 7.27.1, put on a
> layer and run on real footage**, with its controls, groups and factory presets read back
> out of the running host. **No audio spectrum has ever reached it**, though: the
> audio-reactive controls are wired up and Resolume recognises them, but they've never been
> driven. The OpenFX build has only ever been exercised by a test probe, and has never been
> opened in Resolve. Check it in your own rig before you trust it in a show.

An analogue radio mic's companding circuit, with your footage pushed through it
instead of a microphone signal, as an FFGL plugin for [Resolume](https://resolume.com)
Arena and Avenue, and the same thing again as an OpenFX plugin for Resolve, Nuke,
Natron and Vegas.

The [project page](https://stoatworks-labs.com/software/compander/) has the downloads, the [user guide](https://stoatworks-labs.com/software/compander/guide/) and the video.

A wireless link can't carry the dynamic range of what's sent down it. So the
transmitter squashes it (pre-emphasis to lift the quiet top end above the noise,
then a compressor that halves the signal's excursion in dB) and the receiver
does the exact opposite, expanding it back out and de-emphasising. In between
sits a link with a noise floor, a ceiling, and no opinion about either.

```
in → EMPHASIS → COMPRESS → [ link: level, ceiling, noise ] → EXPAND → DE-EMPHASIS → out
```

Get every stage right and almost nothing happens: a working radio mic sounds
like a cable. Everything this plugin is for comes from the two ends disagreeing.

**Video:** [What it does, in 50 seconds](https://www.youtube.com/watch?v=AMorya_4GKE)

**Browser demo:** [compander-demo.stoatworks-labs.com](https://compander-demo.stoatworks-labs.com/), the plugin's own shaders in WebGL2, no install. It's a demo, not the plugin; see [below](#browser-demo).

![Compander's synthetic test scene through the shipped shaders: a flat band, hard edges, two combs and a ramp](docs/hero.png)

<sub>Rendered by the plugin's own offline harness in a headless GL context rather than captured from Resolume. Actual frames through the shipped shaders, on a synthetic scene built to make companding measurable: a flat band, hard vertical edges, two one-pixel combs at ninety degrees to each other, and a ramp.</sub>

<!-- downloads:start -->

## Download

**[v0.1.4](https://github.com/stoatworks-labs/compander/releases/tag/v0.1.4)** — prebuilt for macOS, Windows and Linux. Pick your platform:

<details>
<summary><b>macOS</b> — Universal (Apple Silicon + Intel)</summary>

| Build | Download | Size |
| --- | --- | --- |
| Universal (Apple Silicon + Intel) · .dmg disk image | [`compander-0.1.4-macos-universal.dmg`](https://github.com/stoatworks-labs/compander/releases/download/v0.1.4/compander-0.1.4-macos-universal.dmg) | 223 KB |
| Universal (Apple Silicon + Intel) · .zip archive | [`compander-macos-universal.zip`](https://github.com/stoatworks-labs/compander/releases/latest/download/compander-macos-universal.zip) | 186 KB |
| Universal (Apple Silicon + Intel) · .zip archive (OpenFX — Resolve, Vegas, Nuke) | [`compander-ofx-macos-universal.zip`](https://github.com/stoatworks-labs/compander/releases/latest/download/compander-ofx-macos-universal.zip) | 253 KB |

</details>

<details>
<summary><b>Windows</b> — x64</summary>

| Build | Download | Size |
| --- | --- | --- |
| x64 · .exe installer | [`compander-0.1.4-windows-x86_64-setup.exe`](https://github.com/stoatworks-labs/compander/releases/download/v0.1.4/compander-0.1.4-windows-x86_64-setup.exe) | 223 KB |
| x64 · .zip archive | [`compander-windows-x86_64.zip`](https://github.com/stoatworks-labs/compander/releases/latest/download/compander-windows-x86_64.zip) | 118 KB |
| x64 · .zip archive (OpenFX — Resolve, Vegas, Nuke) | [`compander-ofx-windows-x86_64.zip`](https://github.com/stoatworks-labs/compander/releases/latest/download/compander-ofx-windows-x86_64.zip) | 66 KB |

</details>

<details>
<summary><b>Linux</b> — x64</summary>

| Build | Download | Size |
| --- | --- | --- |
| x64 · .zip archive (OpenFX — Resolve, Vegas, Nuke) | [`compander-ofx-linux-x86_64.zip`](https://github.com/stoatworks-labs/compander/releases/latest/download/compander-ofx-linux-x86_64.zip) | 741 KB |

</details>

All builds, checksums and release notes: [github.com/stoatworks-labs/compander/releases](https://github.com/stoatworks-labs/compander/releases).

macOS builds are signed and notarised and open normally. The Windows builds are unsigned, so SmartScreen warns once.

<!-- downloads:end -->

## What it does

- **Compress** and **Expand** are set independently, so you can run half the
  chain. Compress with nothing expanding and the picture goes flat and bright,
  shadows lifted off the floor, edges screaming. Expand with nothing compressed
  and it goes contrasty and dead, blacks crushed, fine detail sucked out of
  anything dim.
- **Emphasis** is the pre-emphasis network, in dB of lift on the detail band.
- **Tilt** is the mismatch between the two emphasis networks: matched in the
  middle, no de-emphasis at all at the top, de-emphasised twice at the bottom.
- **Link Level**, **Noise** and **Headroom** are the link itself. Drop the level
  and the signal sits closer to a noise floor that hasn't moved, so the expander
  restores the picture and the hiss by different amounts and the shadows breathe.
- **Time Constant** is the one that makes this a video effect rather than an
  audio compressor pointed at a picture. See below.
- **Sidechain** can hand the compressor a **real audio envelope** instead of the
  picture's own. A compander is a circuit whose gain is driven by an audio
  envelope, so this is the circuit being fed the kind of signal it was built for,
  with the picture standing in for the carrier.

## The time constant is a distance

A signal on a wire has one axis, time. When that signal is a picture, time is the
scan. So a compander's attack and release convert, exactly, into a distance
along the line:

| Time Constant | at 1920 wide | what you see |
|---|---|---|
| 0.2 µs | 7 samples | haloing tight to every edge |
| 5 µs | 185 samples | a smear off the side of things |
| 60 µs | about a line | streaks pulling down the frame |
| 2 ms | about 37 lines | broad vertical banding |
| 20 ms | half a frame | the whole picture pumping |

It's **causal**, so the smear trails to the right of a bright object and leaves
its left edge alone, and it **wraps line to line**, because that's where the
signal was a moment ago.

The processing is horizontal and there's no vertical equivalent. A link carries
one signal with one frequency axis: a vertical edge is a high frequency to a
transmitter, and a horizontal edge isn't a frequency at all. It's the next
line.

## Presets

Ten real systems: a broadband two-to-one VCA compander, a high-density two-band
one, a digital hybrid, a receiver fading on the wrong side of the room, something
cheap from a market stall, a consumer tape format's luma channel, a satellite
up-link, an ENG microwave truck, and the two half-chains on their own.

They're named for what they are rather than for whose trademark they are. This
isn't anybody's product and doesn't claim to be a measurement of one.

**Resolume's own preset menu** (the dropdown at the top of the effect's panel)
has fourteen from v0.1.5: the ten above, which also set the Preset control so
the two agree, plus four the control doesn't have. **Weak Link** is about 5 dB
down into the link with the noise floor well up, so the shadows breathe;
**Wrong Decoder** is a 2:1 compressor into a receiver expanding harder than
that, at 1:2.65; **Emphasis Mismatch** is heavy pre-emphasis into a receiver
that takes too little of it back off, so the edges ring; **Slow Smear** is a
matched pair with the detector slowed to about 6 ms, so the gain change pulls
broad bands down the frame. There's nothing to install: the first time Arena or
Avenue loads Compander, it writes them into `Documents/Resolume
Arena/Presets/Video Effects/SW Compander/` (Avenue's own folder in Avenue) before
Resolume reads that folder. Loaded anywhere but Resolume, it writes nothing.
They leave Mix, Sidechain, the Audio group (Audio, Audio Amount, Audio Band,
Audio Tilt) and Arena's Opacity alone. Compander only replaces a preset it wrote
and you haven't changed: edit one and yours stays, delete one and it stays gone.
Delete the folder to get them all back, or set `STOATWORKS_ARENA_PRESETS=off` to
stop it writing anything.

## Browser demo

**<https://compander-demo.stoatworks-labs.com/>** runs the plugin's own eight shader
programs in WebGL2, pass for pass on the same half-float buffers, with every control it
declares under its own name, group and default, and the ten presets. The shaders are
spliced into `demo/shaders.js` unedited, and `demo/tools/check_shaders.py` fails
`tools/verify.sh` on a changed character or a changed preset row. The CPU half (the control
conversions, the gain tables, the detector's pass plan, the frame logic) is a JavaScript
port, and `tools/verify.sh` holds it to the plugin twice: against the plugin's own C++, and
picture for picture against the real plugin class through `cmtest --pipe`, where every
channel of 330 frames comes out within one level of 255. A browser has no audio, so the
Audio input, Audio Band and Audio Tilt aren't on the page and the sidechain runs on silence.
It needs WebGL2 with `EXT_color_buffer_float`. It's a demo, not the plugin, and the page
says what it doesn't reproduce.

## Build

```
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
cmake --install build
```

`cmake --install` drops the bundle into `~/Documents/Resolume Arena/Extra Effects`.

You'll need the FFGL SDK submodule: `git submodule update --init --recursive`.

## Status

Verified by measurement, in `tools/verify.sh`:

- the compander's round trip cancels to 3e-6 dB wherever its gain law is
  unbounded, and provably stops cancelling where the boost runs out;
- the parallel envelope detector equals a strictly serial implementation of the
  same law to float precision, and a coefficient that's wrong on purpose is caught;
- a flat field comes back **byte-identical** through a matched pair;
- detail along the scan moves 6.7× while detail across it moves 1.5×, measured
  from two combs that are identical at source;
- all ten presets survive all three host behaviours, including the one that
  ignores parameter events, which is Resolume;
- no control is dead, and no two presets render the same picture;
- each frame drawn three times at the same moment, as Resolume does, leaves the
  plugin where drawing it once does: with a synthetic spectrum, loud for five
  frames and then silent, the audio envelope two frames into the silence is
  0.6412 drawn once and 0.6412 drawn three times (`cmtest --repeat`; the code
  before v0.1.5 gave 0.0000 for the repeated one);
- Resolume's preset menu matches the Preset control
  (`tools/arena_presets_table.py --check`, and the preset kit's
  `build . --check` on the compiled-in XML);
- 0.73–1.09 ms a frame at 1920×1080 on an M4 Max.

Confirmed in Resolume Arena 7.27.1, on a layer, rendering real footage:

- all 24 controls present with the right names, none truncated by the host's
  16-character limit;
- all eight parameter groups drawn in order, no duplicates;
- **factory presets apply, survive the host pushing parameters at them for eight
  seconds of live rendering, and fall back to Custom on a real edit**;
- Resolume draws the audio-source picker on the Audio input, so the FFT buffer is
  declared correctly.

Confirmed in Resolume Arena 7.29 on macOS, from v0.1.5: every preset is in
Resolume's own menu, and applying each one gives exactly the values it asks for
(`arena_presets.py check`). That check sets values and reads them back.

**From v0.1.5 the audio envelope falls away in Resolume as it was meant to.** It
rises at once and falls over about a sixth of a second. Before v0.1.5 a draw with
no time since the last one applied a whole release, and Resolume draws each
instant more than once (the preview and the output), so on the second draw every
falling level dropped straight to the spectrum and the fall never happened. Now
no time passed means no release; only the very first frame takes the level
outright. The fix is checked against a synthetic spectrum in the harness, not
against Resolume's own, which still has never reached the plugin.

**Not verified.** **No audio spectrum has ever reached the plugin**: the test
machine's Arena had its composition audio muted, so there was nothing to analyse.
The audio controls are wired up and recognised but undriven; if they do nothing for
you, check the log for `audio input active`. The OpenFX build loads and renders
under a test probe but has never been opened in Resolve. The Windows build is
compiled by CI and every release since v0.1.0 ships an x64 installer and both zips, but
nothing has ever run it on Windows.

The two builds differ in one place, on purpose: a CPU can run the detector's
serial recursion directly, so the OpenFX build computes the envelope law exactly,
while the FFGL build gets the same answer by recursive doubling on the GPU.
The OpenFX build has no audio sidechain, because OpenFX has no audio input.

## Licence

MIT. See [LICENSE](LICENSE).
