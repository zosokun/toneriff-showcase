# ToneRiff

ToneRiff is an editor for the HX Stomp guitar pedal that runs in the browser.
You can edit preset files offline, or plug in the pedal and edit it live:
blocks, snapshots, footswitches, IRs and favorites. It can also talk to the
pedal over Wi-Fi through AirRiff, a small ESP32 box running my own build of the
open-source
[ToneRelay](https://github.com/mpeskett88/ToneRelay) firmware (MIT license;
credit to its authors), with my
patches on top (home-network lock, pairing, setup password, a reconnect fix).

I built it as a hobby project, working with Claude Code as my coding assistant.
I set the goals, test changes on my own pedal, and decide what ships. We picked
the language that best fit the job: TypeScript, since it runs in the browser
and can talk to the pedal over WebUSB. My own programming background is C#.

## Screenshots

![Preset list from the pedal over Wi-Fi](img/presets.png)
![Same preset, light theme](img/editor-light.png)
![Editor](img/editor.png)
![Cab mic placement](img/cab-mic.png)
![IR manager](img/irs.png)
![AirRiff box window](img/box.png)

## How it works

```
  ToneRiff (browser app)
     |                  |
     | USB              | Wi-Fi
     | (WebUSB)         |
     |                  v
     |         AirRiff box (ESP32)
     |                  |
     |                  | USB
     v                  v
            HX Stomp pedal
```

- **Live, over USB:** Chrome talks to the pedal directly with WebUSB.
- **Live, over Wi-Fi:** the AirRiff box sits next to the pedal and relays
  between it and the app.
- **Offline:** open, edit and save preset files with no pedal at all.
- **Local app:** a laptop package that runs on its own, no internet needed,
  for gigs.

The box has two modes. At home it joins my Wi-Fi and only fully answers an app
that has been paired with it. At a gig it makes its own network, so it
works in venues with no Wi-Fi.

ToneRiff includes a model list from the open-source
[helixgen-core](https://github.com/sheax0r/helixgen-core) project. It doesn't
include any Line 6 software.

## What was hard

- **Working out the USB protocol by observation.** I recorded the USB
  traffic between my own pedal and the official editor, worked out what each
  message does, and checked each one on the real pedal.
- **Keeping the editor and the pedal in sync.** Edits go both ways: turn a knob
  on the pedal and the screen follows. The tricky part is timing. If you edit
  something while the pedal is still answering a bigger change, the first version
  threw your edit away. ToneRiff keeps it and tells you it's out of step.
- **Trusting a restore.** A full restore used to report success without
  checking. Now every slot is read back and compared, and the first mismatch
  stops the run and says which slot failed.
- **The Wi-Fi box.** Chrome slows down timers in background tabs, so the
  keep-alive stopped and the box hung up. The fix, a heartbeat in a background worker, is built and tested on the fake
  pedal; it is waiting for its real-box test. I also locked the box down: pairing, home-network lock,
  and a setup password.
- **Testing without the pedal.** I built a fake pedal in code that imitates the real one's replies, so most tests run on any machine.

## Testing

- 700+ automated tests: unit tests on made-up data, plus browser end-to-end
  tests (Playwright) against the fake pedal.
- The full suite has to pass three runs in a row before I call a build stable.
- I try features on the real pedal, one change at a time,
  and compare what the app shows with the pedal's own screen and the sound.

## Status

Phase 1, a stable core, is in progress. Most features are tried on the real
pedal, and a few built ones are still waiting for their pedal test. Next up: a
round of stability fixes, then touch and iPad support. Built with React,
TypeScript, Vite and Playwright.

**Source is private; happy to walk through it live.**

Alex

*ToneRiff is an independent hobby project. It is not affiliated with or
endorsed by Line 6. "Line 6", "HX Stomp" and "HX Edit" are trademarks of
their respective owners.*
