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

For Channel 1 gain-reduction calibration, watch only the GR candidates:

```sh
node ilive-analysis/ahnet-probe.js \
  --host 192.168.15.32 \
  --force-meter-handle \
  --handle 0x002e \
  --param 0x001d \
  --subscribe-delay 5000 \
  --meters-only \
  --banks 5 \
  --mark-stdin \
  --watch 4:0,4:64,5:0 \
  --watch-interval 1000
```

The watched values are:

```text
4:0   Input 1 gate gain reduction
4:64  Input 1 compressor gain reduction
5:0   Input 1 limiter gain reduction
```

## Output Meter Tests

Route the built-in signal generator to one output at a time:

- Aux 1
- Aux 2
- Aux 6
- Main Left
- Main Right

Use known generator and send/master levels such as `0 dB`, `-10 dB`, and `-20 dB` to calibrate scaling.

The extracted signal-generator object is:

```text
Signal Generator Manager
```

The Java message class names these parameters:

```text
M_SIGNAL_TYPE_SELECT = 0x8000
M_FREQ_CONTROL       = 0x8001
M_GAIN_CONTROL       = 0x8002
M_SIG_GEN_MUTE       = 0x8003
```

Signal type enum names:

```text
SIG_GEN_SINE
SIG_GEN_WHITE_NOISE
SIG_GEN_PINK_NOISE
SIG_GEN_BAND_PASS_NOISE
```

## Known Caveats

- iLive Editor and a second AHNet client can both connect, but session ids and UDP source ports may change.
- Meter bank handles are discovered per session and should not be hard-coded.
- Some banks contain status-like or wrap-like values and should not be treated as level meters without a controlled test.
- Companion image feedback rendering can add latency compared with iLive Editor's native meter UI.
