# BLINKITA 13: ephemeris and Chiron integration

**Status:** implementation draft on `codex/blinkita13-method-foundation`; not yet independently validated or published to the live site.

## Separate three layers

1. **Astronomical positions:** the chart pages now load the pinned `@astrologer/ephemera@0.4.1` browser module and its `1as-chiron` WebAssembly build. The code requests geocentric apparent ecliptic positions (`apparent: true`) for the Sun, Moon, planets, Pluto and Chiron, plus the Ascendant. The module reports ecliptic/equinox-of-date coordinates.
2. **BLINKITA constellation mapping:** positions have the library's longitude nutation term removed and are transformed into the mean J2000 ecliptic frame before mapping into the app's existing thirteen sectors and personal house sequence. The inverse rotation uses the IAU 2006 equinox-based zeta, z and theta angles and the library's IAU 2006 mean obliquity. The bounds are assumed to be in that same J2000 ecliptic frame, based on the prior BLINKITA longitude correction; the full implementation has not yet been independently compared against a reference set of transformed IAU boundary vectors, so this frame match remains provisional. Those boundaries and the 13-house design remain BLINKITA model choices; using an ephemeris does not make the interpretation a scientific result.
3. **Symbolic Chiron rule:** BLINKITA assigns Chiron as a *symbolic* ruler of Ophiuchus, associated in this model with healing, learning through vulnerability and integration. This is a new BLINKITA interpretive rule, not an astronomical fact, ancient consensus, or claim that Chiron is physically located in Ophiuchus.

## Data, licensing and privacy

The package version is pinned to 0.4.1 and identifies its license as MIT. Its documented `1as-chiron` build includes Chiron data; Chiron coverage is documented as 1600–2500. The package author reports comparisons with JPL Horizons, including approximately 0.02 arcsecond for the dedicated Chiron data. BLINKITA has not independently reproduced those comparisons, so the app links to the author's accuracy notes rather than presenting those figures as BLINKITA-verified.

The browser downloads the public module, WebAssembly code and ephemeris data from jsDelivr. Birth date, time and selected coordinates are passed only to the in-browser calculation and are not included in those requests. The separate place-search control continues to send the entered city and country to OpenStreetMap/Nominatim, as disclosed in the form.

Dates for which Chiron is not available should still produce a chart without a Chiron point; unavailable Pluto data is likewise omitted rather than making the entire chart fail.

## Compatibility note

This changes the position engine for the whole natal chart, not only Chiron. Previously displayed results from the approximate calculator are not directly comparable. The integration has not yet received a runtime/browser check in this draft branch. Before treating chart output as final, verify the implemented 3D frame transformation and compare representative dates, body positions and boundary classifications against an independent reference. Do not use the earlier Chiron position or house for any sample chart as a confirmed result until recalculated under this engine.

## Sources

- [Ephemera package README and license](https://github.com/intellecat/ephemera)
- [Ephemera JavaScript guide: browser module, Chiron build and coordinate conventions](https://github.com/intellecat/ephemera/blob/main/docs/guide.md)
- [Ephemera accuracy notes](https://github.com/intellecat/ephemera/blob/main/docs/accuracy.md)
- [ERFA IAU 2006 precession angles](https://github.com/liberfa/erfa/blob/master/src/p06e.c)
- [ERFA IAU 2006 mean obliquity](https://github.com/liberfa/erfa/blob/master/src/obl06.c)
