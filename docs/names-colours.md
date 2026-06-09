# Names and Colours

## Input Name Colour Manager

Root object name:

```text
Input Channel Name Colour Manager
```

In live tests the manager returned handle `0x000e`, but clients should discover it.

The manager parameter for input channel name batch requests is `0x0020`.

The extracted Java class `cNameColourManagerMess` exposes:

```text
M_NAME_COLOUR_MGR_CHANNEL_NAME_BASE
```

The extracted native simulator shows equivalent name/colour manager root objects
for the other channel families:

```text
Mono Group Channel Name Colour Manager
Stereo Group Channel Name Colour Manager
Mono Aux Channel Name Colour Manager
Stereo Aux Channel Name Colour Manager
Mono FX Send Channel Name Colour Manager
Stereo FX Send Channel Name Colour Manager
Main Channel Name Colour Manager
Mono Matrix Channel Name Colour Manager
Stereo Matrix Channel Name Colour Manager
FX Return Channel Name Colour Manager
DCA Channel Name Colour Manager
Monitor Channel Name Colour Manager
```

These should use the same request pattern as inputs until proven otherwise, but
the object handles and per-channel object ids must be discovered per session.

## Batch Name Request

Example request for channel 2, zero-based index `1`:

```text
f0 00 01 00 0e 00 02 00 06 00 0a 00 00 00 20 80 01 80 01 00 ff f7
```

Important detail: the request terminator observed for this path is:

```text
00 ff
```

not the meter subscription terminator `ff 00`.

## Per-Channel Objects

The input channel per-channel objects were observed as:

```text
Channel 1 = object 0x0131
Channel 2 = object 0x0132
Channel 3 = object 0x0133
...
```

## Name and Colour Parameters

Per-channel frames use:

```text
0x8020 = channel name
0x8021 = channel colour index
```

Example channel 2 name frame:

```text
f0 00 07 01 32 00 0e 80 20 00 09 59 45 4c 4c 4f 57 21 21 00 f7
```

Decoded name:

```text
YELLOW!!
```

Example channel 2 colour frame:

```text
f0 00 07 01 32 00 0e 80 21 00 01 03 f7
```

Decoded colour index:

```text
3
```

## Observed Colour Indexes

Observed indexes from live test labels:

```text
0 = black
1 = red
2 = green
3 = yellow
4 = purple
5 = purple variant
6 = blue
```

The exact RGB values are a UI decision in the Companion implementation.
