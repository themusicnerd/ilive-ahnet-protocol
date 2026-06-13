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

The extracted `ciDRLiveMeteringMess` class defines the 11 bank messages and
their sizes:

```text
bank 0: M_METERING_MESSAGE1  = 0x8000, values=128, global meter start=0
bank 1: M_METERING_MESSAGE2  = 0x8001, values=128, global meter start=128
bank 2: M_METERING_MESSAGE3  = 0x8002, values=128, global meter start=256
bank 3: M_METERING_MESSAGE4  = 0x8003, values=128, global meter start=384
bank 4: M_METERING_MESSAGE5  = 0x8004, values=128, global meter start=512
bank 5: M_METERING_MESSAGE6  = 0x8005, values=128, global meter start=640
bank 6: M_METERING_MESSAGE7  = 0x8006, values=128, global meter start=768
bank 7: M_METERING_MESSAGE8  = 0x8007, values=128, global meter start=896
bank 8: M_METERING_MESSAGE9  = 0x8008, values=80,  global meter start=1024
bank 9: M_METERING_MESSAGE10 = 0x8009, values=80,  global meter start=1104
bank 10:M_METERING_MESSAGE11 = 0x800a, values=126, global meter start=1184
```

Total meter count in the class is `1310`.

The repeated meter-value parameters start after the first 12 metering control
parameters:

```text
M_REPEAT_METERING_MESSAGE1  = 0x800c
M_REPEAT_METERING_MESSAGE2  = 0x808c
M_REPEAT_METERING_MESSAGE3  = 0x810c
M_REPEAT_METERING_MESSAGE4  = 0x818c
M_REPEAT_METERING_MESSAGE5  = 0x820c
M_REPEAT_METERING_MESSAGE6  = 0x828c
M_REPEAT_METERING_MESSAGE7  = 0x830c
M_REPEAT_METERING_MESSAGE8  = 0x838c
M_REPEAT_METERING_MESSAGE9  = 0x840c
M_REPEAT_METERING_MESSAGE10 = 0x845c
M_REPEAT_METERING_MESSAGE11 = 0x84ac
```

## Value Notes

Regular level meters tend to idle around `32769` or `43985` and rise toward `65535`.

Current Companion scaling is approximate:

- regular level display: about `-30 dB` to `+20 dB`
- clip display: near top of scale

Dynamics/gain-reduction meters are not regular level meters and need separate scaling.

Resource names in iLive Editor show the common visual meter scales:

```text
ScaledMonoMeterM30P18C...   likely -30 dB to +18 dB with clip
ScaledStereo...M30P18C...   likely -30 dB to +18 dB with clip
ScaledMonoMeterM42P18C...   likely -42 dB to +18 dB with clip
ScaledMonoMeterM72P18C...   likely -72 dB to +18 dB with clip
GRMeterColour172x9...       gain-reduction meter artwork
```

The Java meter widgets store `dBAtBottomLeftOfMeter`,
`dBAtTopRightOfMeter`, `dBMiddleTransition`, and `dBBottomTransition`.
This confirms the UI is dB-range aware, but the raw AHNet meter value to dB
conversion still needs either deeper decompilation or live calibration.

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

The extracted Java enum `ciDRLiveMeteringMess$eInputMeterType` names these input
meter positions:

```text
INPUT_POST_DIGITAL_ATTEN
INPUT_POST_PEQ
INPUT_POST_COMP
INPUT_POST_LIMITER
INPUT_POST_DELAY
INPUT_POST_GATE_SC_FILTER
INPUT_POST_COMP_SC_FILTER
INPUT_POST_LIMITER_SC_FILTER
INPUT_GATE_GR
INPUT_COMP_GR
INPUT_LIMITER_GR
```

Current strongest Companion mapping:

```text
bank 0, index N-1  = Input Post PreAmp/Trim / post digital atten
bank 1, index N-1  = Input Post Compressor
bank 1, index N+63 = Input Post Limiter/De-Ess
bank 2, index N-1  = Input Post Delay
bank 3, index N-1  = Input Post Compressor side-chain filter
bank 3, index N+63 = Input Post Limiter side-chain filter
```

The extracted `GetParamPoint(inputChannel)` method gives exact parameter bases
for each input meter enum. For channel `N`, use zero-based `ch = N - 1`.
The method folds channels `>=64` back by subtracting 64, matching the observed
secondary index pattern.

```text
INPUT_POST_DIGITAL_ATTEN       0x800c + ch  bank 0:index ch
INPUT_POST_PEQ                 0x804c + ch  bank 0:index 64+ch
INPUT_POST_COMP                0x808c + ch  bank 1:index ch
INPUT_POST_LIMITER             0x80cc + ch  bank 1:index 64+ch
INPUT_POST_DELAY               0x810c + ch  bank 2:index ch
INPUT_POST_GATE_SC_FILTER      0x814c + ch  bank 2:index 64+ch
INPUT_POST_COMP_SC_FILTER      0x818c + ch  bank 3:index ch
INPUT_POST_LIMITER_SC_FILTER   0x81cc + ch  bank 3:index 64+ch
INPUT_GATE_GR                  0x820c + ch  bank 4:index ch
INPUT_COMP_GR                  0x824c + ch  bank 4:index 64+ch
INPUT_LIMITER_GR               0x828c + ch  bank 5:index ch
```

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
- Limiter gain reduction: approximately `0 dB` to `30 dB` on the Editor meter scale

Channel 1 live tests against iLive Editor showed the GR raw values share a
simple scale:

```text
gain reduction dB ~= (65535 - raw) / 256
raw 13 or 14 = 0 dB reduction
```

Observed Channel 1 calibration points:

```text
Gate GR:
0 dB  raw 14
10 dB raw 62962
20 dB raw 60439
30 dB raw 57879
60 dB raw 50122

Compressor GR:
0 dB  raw 13
10 dB raw 62899
20 dB raw 60478
30 dB raw 57905
46 dB raw 53839

Limiter GR:
0 dB  raw 13
10 dB raw 62928
20 dB raw 60406
24 dB raw 59328
```

The extracted simulator also names separate surface meter objects:

```text
Control Surface Gate GR Meter
Control Surface Compressor GR Meter
Control Surface Limiter GR Meter
Control Surface Gate Threshold Meter
Control Surface Comp Threshold Meter
Control Surface Limiter Threshold Meter
Control Surface Compressor OP Meter
Control Surface Limiter OP Meter
```

These names support the idea that threshold/output meters and gain-reduction
meters are separate AHNet parameters, even when they are displayed together in
iLive Editor.

## Mix Meter Enum Names

The extracted Java enum `ciDRLiveMeteringMess$eMIXMeterType` names these mix
meter positions:

```text
MIX_EXT_IN_POST_DIGITAL_ATTEN
MIX_POST_MIX_MATRIX
MIX_POST_PEQ
MIX_POST_GEQ
MIX_POST_COMP
MIX_POST_LIMITER
MIX_POST_FADER_MUTE
MIX_POST_INSERT
MIX_POST_COMP_SC_FILTER
MIX_POST_LIMITER_SC_FILTER
MIX_POST_COMP_GR
MIX_POST_LIMITER_GR
```

These enum names match the output-processing chain and should be used when
mapping aux, group, matrix, and main meter banks.

The extracted `GetParamPoint(mixOutput)` method gives these exact bases. Add the
zero-based mix-output number to the base:

```text
MIX_EXT_IN_POST_DIGITAL_ATTEN   0x82cc + mixOutput  bank 5:index 64+mixOutput
MIX_POST_MIX_MATRIX             0x82ec + mixOutput  bank 5:index 96+mixOutput
MIX_POST_PEQ                    0x830c + mixOutput  bank 6:index mixOutput
MIX_POST_GEQ                    0x832c + mixOutput  bank 6:index 32+mixOutput
MIX_POST_COMP                   0x834c + mixOutput  bank 6:index 64+mixOutput
MIX_POST_LIMITER                0x836c + mixOutput  bank 6:index 96+mixOutput
MIX_POST_FADER_MUTE             0x838c + mixOutput  bank 7:index mixOutput
MIX_POST_INSERT                 0x83ac + mixOutput  bank 7:index 32+mixOutput
MIX_POST_COMP_SC_FILTER         0x83cc + mixOutput  bank 7:index 64+mixOutput
MIX_POST_LIMITER_SC_FILTER      0x83ec + mixOutput  bank 7:index 96+mixOutput
MIX_POST_COMP_GR                0x840c + mixOutput  bank 8:index mixOutput
MIX_POST_LIMITER_GR             0x842c + mixOutput  bank 8:index 32+mixOutput
```

## Monitor, FX, And RTA Enum Names

Extracted monitor meter names:

```text
PAFL_LEFT
PAFL_RIGHT
PAFL_MONO
TALKBACK
OSCILATOR
PAFL_EXT_INPUT_LEFT
PAFL_EXT_INPUT_RIGHT
```

Extracted FX unit meter names:

```text
FX_SEND_LEFT
FX_SEND_RIGHT
FX_SEND_MONO
FX_RETURN_LEFT_PRE_FADE_PRE_EQ
FX_RETURN_RIGHT_PRE_FADE_PRE_EQ
FX_LEFT_TAP
FX_RIGHT_TAP
FX_RETURN_LEFT_PRE_FADE_POST_EQ
FX_RETURN_RIGHT_PRE_FADE_POST_EQ
FX_DYNAMIC_FX_GR
```

Extracted FX output and RTA meter names:

```text
FX_OUTPUT_1 ... FX_OUTPUT_8
RTA_LEFT
RTA_RIGHT
```

Monitor meter parameter base:

```text
PAFL_LEFT            0x844c bank 8:index 64
PAFL_RIGHT           0x844d bank 8:index 65
PAFL_MONO            0x844e bank 8:index 66
TALKBACK             0x844f bank 8:index 67
OSCILATOR            0x8450 bank 8:index 68
PAFL_EXT_INPUT_LEFT  0x8451 bank 8:index 69
PAFL_EXT_INPUT_RIGHT 0x8452 bank 8:index 70
```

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
