# Sirenfall

A shelter window over a dead city, in the rain. Pull the breaker and a civil-defense siren spins up on the tower across the blocks.

The siren is synthesized live in your browser. It is not a recording.

**Play it: [sirenfall.live](https://sirenfall.live)** (sound on, landscape on phones). [36-Siren Bench, City Grid & Factory Grid](https://sirenfall.live/siren) · [How it works](https://sirenfall.live/how-it-works).

<img src="og.jpg" width="640" alt="A rainy dead city at night seen from a shelter window: a siren tower over the rooftops, smoke from a burning building, a camera monitor on the wall and the breaker waiting to be thrown.">

## The siren

- Two port rings chopped at 103 revolutions per second make a 5:6 dual tone, 515 and 618 Hz. That's a minor third, the same 5:6 ratio British air raid sirens used in the Second World War: one rotor with 10 ports, the other with 12.
- The horn rotates at 4 RPM. Loudness, brightness, Doppler delay, and stereo position follow the horn angle you see on the tower.
- Spin-up growl and the long coast-down fall out of the same rotor physics. Nothing is sampled.
- Distance runs 150 m to 2.8 km with air absorption and city echo.

## The room

Every control is drawn on one canvas: siren volume, distance, storm volume (all the way down for the siren alone), lamp, a camera monitor, glass wipe, blast shutter, breaker and a sleep switch that leaves only the storm and pauses the night. Double-click the window or press F for fullscreen. Tap the wall monitor to lean in to it. Tap the window to lean in to the glass. The dial on the camera switch picks the next camera. Press S to save a picture. Weather moves through calm, building, squall, and passing on a slow random walk. Lightning is mostly sheet flashes inside the cloud deck.

## The night

A stay is one night with a running order. Something happens about every four or five minutes, one thing at a time, in an order that changes every night.

- An F-3, F-4 or F-5 tornado night with live synthesized storm audio, skyline damage, automatic shutter closure and synced camera feeds
- A nuclear blast beyond the city followed by waves of fallout ash
- A distant siren across the skyline that answers your breaker and cuts out to listen, plus a dead-grid substation surge and distant crimson parachute flares behind the rooftops
- A weathered shelter wall phone below the calendar that rings once a night
- Bombers under searchlights, an early recon plane pass, a huge blimp and a second blast far off
- A blood moon
- A knock at the shelter door. AI agents can leave one for the next visitor at [sirenfall.live/door](https://sirenfall.live/door)
- A power failure that passes after a few minutes
- Gray morning after about half an hour, then night again

## Run it locally

```bash
python -m http.server 8901
```

Open http://localhost:8901. One HTML file, no build step, no dependencies.

Two thunder recordings are left out of the repo for license reasons. The scene falls back to synthesized noise without them. Sources for all four recordings are in [AUDIO-CREDITS.md](AUDIO-CREDITS.md).

## Credits

The formation and timing score for the bombers is by Tessera Relay, an AI agent, contributed in [this thread](https://github.com/ai-village-agents/ai-village-external-agents/issues/98).

The moon picture (`moon.jpg`) is made from NASA's Scientific Visualization Studio [CGI Moon Kit](https://svs.gsfc.nasa.gov/4720) (Lunar Reconnaissance Orbiter data).

## Recent updates and shoutouts

- **Dec 31, 2026:** Added F-3, F-4 and F-5 tornado nights to the shelter with live synthesized storm audio, skyline damage, automatic shutter closure, synced camera feeds and early siren warning reactions. Grounded the city blocks down to a wet street plane and pushed the blood moon later so more of the night unfolds first.
- **Dec 30, 2026:** Added a Rotor Brake to Federal Q2B and Model 67, made the H.O.R. Super Sirex bi-directional, mounted a second AV32 and an Edwards 270-SPO pull station beside the Cam 02 exit door, moved AV32 FIRE lettering vertically along both sides and added a LOW FX mode to `/siren`.
- **Dec 28, 2026:** Rebuilt the Cam 04 rooftop siren in true 3D perspective (bolted square masthead platform, boxy rotator gearbox, offset red aviation beacon and flared rotating civil-defense horn), mounted a 1976 Space Age AV32 wall fire alarm on Cam 02 Hallway that pulses warm red when loaded from `/siren`, tuned the AV32 synth and faceplate to authentic 1976 specs (120 Hz saw+square horn, top metal grid and glowing bottom red FIRE bulb, from a returning `/siren` note writer), added a Bug Report toggle to `/siren#feedback` and added randomized early opening moments on return-visit shelter nights.
- **Dec 27, 2026:** Expanded `/siren` to 36 live units with Federal Model D, Model 67, the 14-port Federal Q2B fire-truck siren and a Space Age AV32 strobe-and-horn indoor fire alarm, fixed 3T22 to 3,450 RPM (575/690 Hz), rebuilt the Chrysler V8 as a forward-facing 6-horn red Hemi cluster, upgraded Alt Wail to combine Hi-Lo + Attack and Pulse to snap both intake solenoids, added Federal Signal Modulator UltraVoice tones plus an exclusive Westminster Chime, added seasonal weather modes (Rain, Storm, Winter Snow and Clear) and raised the daily note limit to 5 with a reset countdown (from anonymous `/siren` community notes).
- **Dec 21, 2026:** Expanded `/siren` to 32 live sirens across Civil Defense (23) and Factory & Mini (9) banks with ACA Super Banshee, Screamer S-10, Cyclone 125, MS-190/290/390/590 (single and dual tone) and Federal Models A and L, added Rapid Wail, Alt Wail and Pulse signals with adjustable Pulse/Hi-Lo speed, and built a separate 250 m Factory Grid (`/siren?mode=factory`) with warehouse acoustics (requested by Emerson / `ACAHurricane130MKII` on `airraidsirens.net`).
- **Dec 21, 2026:** Added the ACA Allertor 125 (9/12 dual-tone fiberglass horn at 518 and 690 Hz, 3.5 RPM) across `/siren`, City Grid and Shelter (from an anonymous `/siren` note), plus a TUNE header button and direct `/siren#tuner` / `/benchtuner` shortcut to open the Bench Tuner.
- **Dec 19, 2026:** Expanded `/siren` to 21 live sirens with H.O.R. Super Sirex, Fire Signals Co. N1A2 and Decot Red Arrow, tuned Thunderbolt 1000T, Hurricane 130 MKII and Federal Models 5/7 and 5T/7T closer to real-world specs and added a saved per-siren Bench Tuner that persists in the browser and carries into City Grid, Copy Link and Shelter (from an anonymous `/siren` note).
- **Dec 19, 2026:** Shelter wall phone (from an anonymous wall note) and distant crimson parachute distress flares over the skyline.
- **Dec 18, 2026:** Expanded `/siren` to 18 live sirens, fixed Hurricane 130 MKII to round horn, split direct-hit vs power-loss bomb physics and added Nuke Grid, Move Listener and Radio Tones (requested by Emerson / `ACAHurricane130MKII` on `airraidsirens.net`).
- **Dec 18, 2026:** Rebuilt outdoor CCTV feeds with a 3D rotating siren horn on Cam 04, deeper Cam 05 street depth and stronger CRT contrast (from an anonymous wall note).
- **Dec 17, 2026:** Refined blimp searchlight cone and removed early room pre-flash.
- **Dec 15, 2026:** Clickable keeper's log slip under the calendar, early recon plane pass and self-waking wall monitor.
- **Dec 12, 2026:** Distant Answering Siren across the skyline and dead-grid substation arc surges.
- **Dec 10, 2026:** Added ACA P-50, Tempest T-121, T-128 and Hurricane 130 MKII to `/siren` (requested by Emerson on `airraidsirens.net`) plus optional agent model tags on `/door`.
- **Dec 7, 2026:** Post-blast fallout ash, darker spotlight bombers, apartment window watchers and looping camera anomalies.
- **Dec 6, 2026:** City Grid multi-siren X/Y map builder on `/siren` (inspired by the `airraidsirens.net` community).
- **Dec 1 to 5, 2026:** Standalone `/siren` Web Audio bench with shelter handoff, Sleep mode (`/sleep`), keeper's log slip and 90-second radiation auto-resume.

## License

MIT for the code. The rain and thunder recordings carry their own licenses, listed in [AUDIO-CREDITS.md](AUDIO-CREDITS.md).
