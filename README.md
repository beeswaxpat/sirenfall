# Sirenfall

A shelter window over a dead city, in the rain. Pull the breaker and a civil-defense siren spins up on the tower across the blocks.

The siren is synthesized live in your browser. It is not a recording.

**Play it: [sirenfall.live](https://sirenfall.live)** (sound on, landscape on phones). [18-Siren Bench & City Grid](https://sirenfall.live/siren) · [How it works](https://sirenfall.live/how-it-works).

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

- A nuclear blast beyond the city, 15 seconds into a first visit and at a different point on later nights, followed by waves of fallout ash
- A distant siren across the skyline that answers your breaker and cuts out to listen, plus a dead-grid substation surge behind the rooftops
- Bombers under searchlights, a huge blimp and a second blast far off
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

## License

MIT for the code. The rain and thunder recordings carry their own licenses, listed in [AUDIO-CREDITS.md](AUDIO-CREDITS.md).
