# Metering

## Packet Shape

Meter data arrives as UDP `f0 ... f7` AHNet frames.

Common prefix:

```text
f0 <session-id> 00 1d <meter-handle> 80 <bank> <declared-length> ...
```

The live iLive tests showed bank packets with 2-byte meter values.

Common declared lengths:

- `0x0100`: 256 bytes, 128 values
- `0x00a0`: 160 bytes, 80 values
- `0x00fc`: 252 bytes, 126 values

## Value Notes

Regular level meters tend to idle around `32769` or `43985` and rise toward `65535`.

Current Companion scaling is approximate:

- regular level display: about `-30 dB` to `+20 dB`
- clip display: near top of scale

Dynamics/gain-reduction meters are not regular level meters and need separate scaling.

## Provisional Input Mapping

Channel indexing is zero-based for the direct input meter positions.

For channel `N`:

```text
primary index   = N - 1
secondary index = N + 63
```

Confirmed channel tests:

```text
Channel 1: bank 0:index 0 and bank 0:index 64
Channel 2: bank 0:index 1 and bank 0:index 65
Channel 3: bank 0:index 2 and bank 0:index 66
```

## Input Tap Points

iLive Editor's Meters / RTA page exposes these input tap points:

- Post PreAmp/Trim
- Post Gate/PEQ
- Post Compressor
- Post Limiter/De-Ess
- Post Delay

Current strongest Companion mapping:

```text
bank 0, index N-1 = Input Post PreAmp/Trim
bank 3, index N-1 = Input Post Limiter/De-Ess
```

Banks `1` and `2` behave like intermediate post-processing taps, but need more controlled testing before being documented as final.

## Dynamics Gain Reduction

Current working map:

```text
Gate GR       bank 4, index N-1
Compressor GR bank 4, index N+63
Limiter GR   bank 5, index N-1
```

Observed ranges from live tests:

- Gate gain reduction: approximately `0 dB` to `60 dB`
- Compressor gain reduction: approximately `0 dB` to `30 dB`
- Limiter gain reduction: approximately `0 dB` to `24 dB`

Gate zero-GR baseline in the Companion implementation is currently treated as raw `43985`.

## Output Candidates

Signal-generator tests found these output meter positions:

```text
Aux 1: bank 6:index 14
Aux 2: bank 6:index 15
Aux 6: bank 6:index 19
Main L: bank 6:index 24
Main R: bank 6:index 25
```

The current first-version Companion implementation supports Aux 1-6 and Main L/R from these positions.

