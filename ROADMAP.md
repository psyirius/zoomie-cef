# Roadmap

Plans for later. Nothing here has been started unless it says so.

## Where things stand

- **Done (22 December 2026):** CEF 158.0.7 for `linux64`, built from scratch in 9 h 15 min. Its program files are byte for byte those of anomalyco's build. It is in a draft release.
- **On hold:** building the other five platforms.
- **For later:** our own patches, below.

## Our own patches to CEF and Chromium

The goal is to carry a small set of our own changes, as Electron does: fixes and improvements taken from Electron, and some of our own.

### How Electron does it

Electron keeps [a `patches` folder](https://github.com/electron/electron/tree/main/patches) with one folder for each project it changes (Chromium, V8, FFmpeg and others). In December 2026 it had 140 patches for Chromium alone.

- Each patch is a commit exported to a file. Its message says why it exists.
- A `.patches` file lists the patches in the order they apply, and `config.json` says which folder goes with which repository.
- Two scripts turn the files into commits on a checkout, and the commits back into files.
- [Its rules](https://github.com/electron/electron/blob/main/docs/development/patches.md) keep the set small: send a fix upstream when possible, and write patches so that they rarely conflict.

### How CEF does it

CEF has the same kind of thing already: about 120 patches in `patch/patches`, listed in order in `patch/patch.cfg`. Its `tools/patcher.py` applies them in the `fetch` step of our build, before Chromium is configured. It stops the build when one doesn't apply.

### The plan

Use CEF's own patcher, and keep Electron's habits.

```text
patches/
  patches.json      the order, and for each patch: its repository, where it came from, and why we have it
  chromium/         changes to Chromium
  v8/, ffmpeg/ ...  changes to projects inside Chromium, when we need them
  cef/              changes to CEF itself
```

1. **Apply them.** In `fetch`, after the checkout, add our patches to the end of CEF's `patch.cfg`, so they apply after CEF's. Changes to CEF itself should work the same way, as its folder is inside Chromium's (`'path': 'cef'`); to be tested. With no patches, the build must stay exactly as it is today.
2. **Check them quickly.** A workflow that only tests whether every patch still applies. It should fetch just the files that the patches touch, so it takes minutes and not hours. It runs on each change to `patches/`, and before a new CEF version is built.
3. **Name the result.** See the first decision below.
4. **Try it with one small patch,** on `linux64` only.
5. **Then the rest,** one patch at a time, on all six platforms.

The other parts of the build need no change. It starts from the last build's objects and rebuilds only what a patch touches, though a change to a widely used header can still mean most of a full build.

### Rules for a patch

- It says why it exists, where it came from (project, commit, author) and when it can be dropped.
- It does one thing. New code goes in new files where possible, with as few edits to existing lines as possible.
- Look in CEF first. It may have the change already.
- Send it upstream, to CEF or Chromium, when it would be useful to others.
- Leave CEF's public headers (`include/`) alone. Programs are built against them, and CEF checks at startup that both sides match.
- Security updates come first: a patch that holds up a new Chromium version is dropped or fixed later.

### Taking patches from Electron

- **Versions differ.** No Electron branch has Chromium 158. The nearest are `45-x-y` (156) and `46-x-y` (160), so expect to adapt patches.
- **Formats differ.** Electron's patches name files as `a/…` and `b/…`. CEF's patcher expects plain paths (`git apply -p0`), so they need converting.
- **Most don't apply to us.** Many exist only to fit Electron's own code.
- **Credit.** Electron is under the MIT licence. Its copyright notice, and each patch's author, stay with what we take, here and in the archives we make.

First looks, not decisions:

| Patch | What it does | For us |
| --- | --- | --- |
| `fix_pulseaudio_stream_and_icon_names` | Gives sound streams on Linux the app's name, not "Chromium" | Worth a look. CEF doesn't have it. Small, so a good first try |
| `osr_shared_texture_remove_keyed_mutex_on_win_dxgi` | Removes a lock that slows down offscreen drawing on Windows | Not needed: CEF has its own (`osr_win_remove_keyed_mutex_2575`) |
| `patch_osr_control_screen_info` | Keeps the screen's details right when drawing offscreen | Probably not needed: CEF's offscreen code overrides the same function |

[OBS's fork of CEF](https://github.com/obsproject/cef) is another place to look. It has a few patches for the same kind of use.

### To decide first

- **The name of a patched build.** Its version comes from CEF's commit, so it would have the same name as an unpatched one. One way is to add a suffix of ours to the release and the archive (`…-1`), leave the version inside CEF's headers as it is, and put the list of patches in the archive.
- **Which patches.** Make a list of what we actually miss before taking anything.
- **Where to write them.** Changing Chromium by hand needs a full checkout, well over 100 GB.
- **How to test them.** Our unpatched `linux64` build matches anomalyco's exactly, so any difference in a patched one comes from the patches. That shows what changed, not that it works. Each patch needs its own test.
- **How many we can look after.** Each one is work at every new CEF version.
