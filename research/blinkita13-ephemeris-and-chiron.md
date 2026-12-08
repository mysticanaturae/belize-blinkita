# BLINKITA 13: ephemeris and Chiron integration

**Status:** implementation draft on `codex/blinkita13-method-foundation`; not yet independently validated or published to the live site.

## Separate three layers

1. **Astronomical positions:** the chart pages now load the pinned `@astrologer/ephemera@0.4.1` browser module and its `1as-chiron` WebAssembly build. The code requests geocentric apparent ecliptic positions (`apparent: false`) for the Sun, Moon, planets, Pluto and Chiron, plus the Ascendant. The module reports ecliptic/equinox-of-date coordinates.
2. **BLINKITA constellation mapping:** positions are converted using the module's J2000 ayanamsa to the coordinate frame used by the existing BLINKITA constellation-sector boundaries, then mapped into the app's existing thirteen sectors and personal house sequence. The current frame conversion is a first-pass longitude-only J2000 offset, not a full 3D coordinate rotation. It has not been independently checked against transformed IAU boundary vectors and should be treated as provisional. Those boundaries and the 13-house design remain BLINKITA model choices; using an ephemeris does not make the interpretation a scientific result.
3. **Symbolic Chiron rule:** BLINKITA assigns Chiron as a *symbolic* ruler of Ophiuchus, associated in this model with healing, learning through vulnerability and integration. This is a new BLINKITA interpretive rule, not an astronomical fact, ancient consensus, or claim that Chiron is physically located in Ophiuchus.

## Data, licensing and privacy

The package version is pinned to 0.4.1 and identifies its license as MIT. Its documented `1as-chiron` build includes Chiron data; Chiron coverage is documented as 1600–2500. The package author reports comparisons with JPL Horizons, including approximately 0.02 arcsecond for the dedicated Chiron data. BLINKITA has not independently reproduced those comparisons, so the app links to the author's accuracy notes rather than presenting those figures as BLINKITA-verified.

The browser downloads the public module, WebAssembly code and ephemeris data from jsDelivr. Birth date, time and selected coordinates are passed only to the in-browser calculation and are not included in those requests. The separate place-search control continues to send the entered city and country to OpenStreetMap/Nominatim, as disclosed in the form.

Dates for which Chiron is not available should still produce a chart without a Chiron point; unavailable Pluto data is likewise omitted rather than making the entire chart fail.

## Compatibility note

This changes the position engine for the whole natal chart, not only Chiron. Previously displayed results from the approximate calculator are not directly comparable. The integration has not yet received a runtime/browser check in this draft branch. Before treating chart output as final, verify the frame transformation and compare representative dates and bodies against an independent reference. Do not use the earlier Chiron position or house for any sample chart as a confirmed result until recalculated under this engine.

## Sources

- [Ephemera package README and license](https://github.com/intellecat/ephemera)
- [Ephemera JavaScript guide: browser module, Chiron build and coordinate conventions](https://github.com/intellecat/ephemera/blob/main/docs/guide.md)
- [Ephemera accuracy notes](https://github.com/intellecat/ephemera/blob/main/docs/accuracy.md)
