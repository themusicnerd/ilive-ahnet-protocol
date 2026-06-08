# Testing Notes

## General

Run one controlled signal at a time.

The built-in iLive signal generator is useful for mapping output buses, because it can be routed to a known destination at a known level without moving physical input signals.

## Input Meter Tests

Recommended sequence for a single input channel:

1. Make noise or send a steady signal with all processing bypassed.
2. Enable EQ and change gain enough to alter level.
3. Disable EQ, enable compressor, and drive compression hard.
4. Disable compressor, enable limiter, and drive limiting hard.
5. Repeat with gate enabled and threshold set so it visibly gates.

Use markers in the probe output when possible.

## Output Meter Tests

Route the built-in signal generator to one output at a time:

- Aux 1
- Aux 2
- Aux 6
- Main Left
- Main Right

Use known generator and send/master levels such as `0 dB`, `-10 dB`, and `-20 dB` to calibrate scaling.

## Known Caveats

- iLive Editor and a second AHNet client can both connect, but session ids and UDP source ports may change.
- Meter bank handles are discovered per session and should not be hard-coded.
- Some banks contain status-like or wrap-like values and should not be treated as level meters without a controlled test.
- Companion image feedback rendering can add latency compared with iLive Editor's native meter UI.

