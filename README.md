<h1 align="center">Impact Soundworks Shreddage 3 Precision - Virtual Electric Bass for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2b8a3e?style=flat&labelColor=1f2328" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-06b6d4?style=flat&labelColor=1f2328" alt="Version 2026"></p>

<p align="center"><i>Impact Soundworks Shreddage 3 Precision - virtual bass instrument, roundwound electric bass, DI tone library, rock and metal bass</i></p>

<p align="center"><img src="./assets/cover.png" alt="Impact Soundworks Shreddage 3 Precision on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">📥 Run the Setup</h2>

<p align="center">
  <a href="https://baker-alan.github.io/impact-soundworks-shreddage-3-precision/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a DI-only pickup blend preset in the Console mixer for faster tone matching on clean bass tracks.
* Fixed note-off choking on the low E string when playing legato runs above 120 BPM.
* Improved memory footprint of the sample pool by roughly 12 percent during multi-instance sessions in Kontakt.
* Removed the legacy 32-bit VST2 wrapper, leaving VST3 and AAX as the supported plugin formats.
* Updated the bundled Kontakt snapshot browser to sort presets by articulation set instead of file name.

## Recent releases

| Version | Date | Highlights |
|---|---|---|
| 1.4.2 | 2026-02-18 | DI pickup blend preset, legato choke fix, lower RAM use |
| 1.4.1 | 2026-01-09 | Snapshot sorting change, installer repair, fret noise velocity curve |
| 1.4.0 | 2025-11-21 | New roundwound articulation layer, 32-bit VST2 removal |
| 1.3.6 | 2025-09-30 | Palm mute release timing, mapping editor zoom, preset rename fix |
| 1.3.5 | 2025-08-12 | String buzz threshold control, Kontakt 8 compatibility, sample path fix |

## Core features

* Four-string electric bass sampled with roundwound strings and direct input capture.
* Separate DI output path plus amp-ready tone presets in the Console mixer.
* Articulation switching for sustains, palm mutes, slides, hammer-ons, and pull-offs.
* Total Articulation Control Technology mapping editor for custom keyswitch layouts.
* Polyphonic and monophonic playback modes with adjustable legato speed.
* Built-in fret noise, string buzz, and release noise layers with independent level controls.
* Standalone, VST3, and AAX plugin formats running inside the Kontakt player or full Kontakt.
* Snapshot browser with per-articulation sorting for quick preset recall.

## Migration from previous versions

Version 1.4 drops the 32-bit VST2 wrapper and moves user snapshots from the shared Documents folder to the Impact Soundworks user data directory. Existing projects that referenced the VST2 plugin will need the plugin slot pointed at the VST3 build. Custom keyswitch maps saved in version 1.3 remain readable, but the mapping editor now stores articulation order separately, so any map with reordered articulations should be reviewed once after loading.

Before updating, open the Snapshot browser, export any presets you edited, and copy the contents of your old snapshot folder to a backup location. Run the new installer, then use the built-in Import Snapshots command in the Shreddage 3 Precision options menu to pull the exported files into the new user data directory. Resave any host project that used the VST2 plugin so it points at VST3.
​
## FAQ
​
### Why does my low E string choke on fast legato passages?

Version 1.4.2 corrected the note-off timing that cut off sustained low E notes during fast legato runs. Update to 1.4.2 or later and reload the instrument in your host.

### Can I keep using my own keyswitch mapping from version 1.3?

Yes. Version 1.4 reads existing mapping files, but articulation order is now stored separately, so open the Total Articulation Control editor and confirm the order once after upgrading.
​
### Which plugin formats does version 1.4 support?

Version 1.4 ships as VST3, AAX, and standalone inside Kontakt. The 32-bit VST2 wrapper was removed in 1.4.0 and will not load in hosts that require it.

### Where are my user snapshots stored after the update?

They live in the Impact Soundworks user data directory under your Windows user profile. Use the Import Snapshots command in the options menu to bring over files exported from version 1.3.

## Notes

Shreddage 3 Precision is a product of Impact Soundworks. Kontakt is a trademark of Native Instruments. Windows is a trademark of Microsoft Corporation. All other product names are the property of their respective owners. Version numbers and dates reflect published release history.

<!-- m:cafcf057f2 -->
