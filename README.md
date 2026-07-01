# Radio Orienteering IOF XML Extensions

Draft extension vocabulary for representing Radio Orienteering concepts in IOF
XML 3.0 without changing or overloading IOF core elements.

## Status

Draft. This repository is a placeholder for small, reviewable steps toward a
documented Radio Orienteering extension vocabulary.

## Namespace

Use this namespace URI for Radio Orienteering IOF XML extension elements:

```xml
xmlns:ro="https://openardf.org/xml/radioorienteering/iof-extensions/1.0"
```

The prefix `ro` is a convention. The namespace URI is the stable identifier.

## Scope

IOF XML core fields should remain schema-valid and semantically plain. Use IOF
XML for starts, finishes, controls, courses, classes, entries, start lists, and
results where those concepts map cleanly to the IOF 3.0 data standard.

Use `ro:*` elements inside IOF `Extensions` for Radio Orienteering concepts
that IOF XML does not natively model, including:

- transmitter roles;
- finish beacons;
- spectator beacons;
- exclusion zones;
- frequencies;
- modulation types;
- antenna polarization;
- power levels;
- transmitter schedules.

## Placement

Place extension data on the nearest IOF element that owns the concept:

- `Control/Extensions` for transmitter role, finish beacon, spectator beacon,
  frequency, modulation, polarization, power, schedule, and control-local
  exclusion zones.
- `CourseControl/Extensions` for course-specific requirements for a particular
  control occurrence.
- `Course/Extensions` for course-wide Radio Orienteering rules.
- `RaceCourseData/Extensions` or event-level `Extensions` for race-wide radio
  rules and defaults.

## Compatibility Rule

Documents using these extensions should remain valid IOF XML 3.0. Radio
Orienteering-specific data belongs under IOF `Extensions`; do not add new
elements to the IOF namespace and do not use IOF-owned namespaces unless IOF
defines and publishes that vocabulary.

## Repository Layout

- [`docs/extension-vocabulary.md`](docs/extension-vocabulary.md) defines the
  initial draft vocabulary.
- [`examples/course-data-radioorienteering.xml`](examples/course-data-radioorienteering.xml)
  shows a minimal IOF CourseData document with Radio Orienteering extensions.
