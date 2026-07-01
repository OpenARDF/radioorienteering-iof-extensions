# Extension Vocabulary

This document defines the first draft of the Radio Orienteering IOF XML
extension vocabulary.

Namespace URI:

```xml
https://openardf.org/xml/radioorienteering/iof-extensions/1.0
```

Recommended prefix:

```xml
ro
```

## Design Rules

- IOF XML 3.0 remains the base interchange format.
- Radio Orienteering data must appear inside IOF `Extensions`.
- Extension elements must use the Radio Orienteering namespace, not the IOF
  namespace.
- Unknown extension elements should not make an otherwise valid IOF document
  invalid.
- Consumers should preserve or report unsupported extension data when possible.

## Draft Elements

### `ro:RadioControl`

Describes the Radio Orienteering role and transmitter properties of an IOF
control.

Suggested location: `Control/Extensions`.

Suggested attributes:

- `role`: one of `Fox`, `FinishBeacon`, `SpectatorBeacon`, `StartBeacon`, or
  another documented role.

Suggested child elements:

- `ro:Frequency`
- `ro:Modulation`
- `ro:Polarization`
- `ro:Power`
- `ro:TransmitSchedule`
- `ro:ExclusionZone`

### `ro:Frequency`

Transmitter frequency.

Suggested attributes:

- `unit`: for example `kHz` or `MHz`.

Element text should contain the numeric frequency.

### `ro:Modulation`

Modulation type, for example `CW`, `AM`, or `FM`.

### `ro:Polarization`

Antenna polarization, for example `Vertical`, `Horizontal`, or `Circular`.

### `ro:Power`

Transmitter power.

Suggested attributes:

- `unit`: for example `W`, `mW`, or `dBm`.

Element text should contain the numeric power.

### `ro:TransmitSchedule`

Human-readable or later structured transmitter schedule. This is intentionally
loose in the first draft.

### `ro:ExclusionZone`

Exclusion zone around a control, transmitter, start, finish, or course feature.

Suggested attributes:

- `unit`: for example `m`.

Element text should contain the numeric radius or a documented structured value.

## Open Questions

- Whether to publish a formal XSD for the extension vocabulary.
- Whether transmitter schedules need a strict structured format in version 1.0.
- Whether exclusion zones need geometry beyond a simple radius.
- Whether roles should be a closed enumeration or an extensible string.
