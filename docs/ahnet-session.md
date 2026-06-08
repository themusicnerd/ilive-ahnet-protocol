# AHNet Session Flow

## Ports

Observed iLive ports:

- TCP `51321`: AHNet object/control session
- UDP `51324`: console AHNet UDP setup/hello port
- UDP session-specific source port from console to client, for example `1035`, `1049`, `1240`
- UDP `51320`: discovery broadcasts/responses

## TCP Hello

The console sends:

```text
e0 00 02 01 02 e7
```

The client echoes it.

The console then sends a session id frame, for example:

```text
e0 00 04 02 02 00 07 e7
```

The client should learn the session id (`0x0007` above), then send:

```text
e0 00 04 02 02 00 01 e7
```

## UDP Hello

After learning the TCP session id, send a UDP hello to console UDP port `51324`.

The final byte before `e7` should match the low byte of the learned session id:

```text
e0 00 04 01 01 00 07 e7
```

The console then sends UDP traffic from a session-specific source port.

## Root Lookup

Root lookups use AHNet `f0 ... f7` frames over TCP.

The metering root object name is:

```text
Metering Sources
```

In the tested system this returned handle `0x002e`, but clients should discover it each session.

## Meter Subscription

Open the metering parameter, observed as `0x001d`:

```text
f0 00 01 00 2e 00 1d 00 08 00 00 f7
```

Subscribe to meter banks using method `0x0002`, payload length `0x0006`, and a payload that selects parameter `0x001d` plus bank index.

Example for bank `0`:

```text
f0 00 01 00 2e 00 02 00 06 00 0a 00 00 00 1d 80 00 80 00 ff 00 f7
```

Repeat for the required bank indexes.

## Keepalive

The client should periodically send:

```text
e0 00 01 03 e7
```

Send it to the console setup UDP port and, once known, the console's session UDP source port.

