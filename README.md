# Allen & Heath iLive AHNet Protocol Notes

Unofficial notes for the Allen & Heath iLive AHNet protocol, captured while adding iLive meter support to a Bitfocus Companion module.

This is not Allen & Heath documentation. It is a working reverse-engineering record intended to help developers build interoperable tooling and verify findings against real hardware.

## Scope

Current confirmed areas:

- AHNet TCP session setup on port `51321`
- AHNet UDP hello and keepalive path
- `Metering Sources` lookup and meter-bank subscription
- Input channel meter bank mapping for selected tap points
- Dynamics gain-reduction candidates for gate, compressor, and limiter
- Input channel name and colour lookup/subscription
- Output meter candidates for Aux 1-6 and Main L/R
- Extracted iLive Editor 1.95 artifact notes, including AHNet class names,
  object names, metering enum names, signal generator clues, and mixer config
  fields

## Hardware Used

Primary test system:

- iLive MixRack at `192.168.1.31`
- iLive Editor 1.95
- Companion module test client

The protocol may be reused by other Allen & Heath families, but this repository only documents behaviour verified on iLive unless otherwise stated.

## Repository Layout

- `docs/ahnet-session.md`: TCP/UDP session setup and object lookup flow
- `docs/metering.md`: meter packet format and provisional bank/index map
- `docs/names-colours.md`: input channel name and colour object notes
- `docs/ilive-editor-artifacts.md`: AHNet clues extracted from iLive Editor
  1.95 JAR/native simulator files
- `docs/mixer-config.md`: mixer configuration object and show-file field notes
- `docs/testing.md`: suggested live tests and known caveats

## Companion Module

The first Companion implementation lives in:

`companion-module-allenheath-dlive-ilive`

The iLive AHNet path currently adds meter variables, meter feedbacks, input channel names/colours, and detected mix config variables.
