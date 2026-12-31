# Changelog

Detailed changelog of [Astronomical Clock](https://AstronomicalClock.eu/). You'll find a [short summary](./WHATSNEW.md) of the latest changes here.

*This browser/PWA edition prioritises speed and low resource usage. It uses a lightweight astronomy engine (instead of Skyfield, DE440 and timezonefinder), resulting in minute-level precision instead of the sub-second precision of the Android version.*

---

## [1.1.8.164] - 2026-12-29

### Added
- Direct link to start GSC with coordinates from another application #1.1.8.163

## Fixed
- Agnihotra calculations didn't have a suitable cache key #1.1.8.164
- Other loc jitter optimisations #1.1.8.164 

## [1.1.8.161] - 2026-12-28

### Changed
- Opening or closing a current or upcoming weather singularity also opens or closes the 9-day weather chart
- Reduced unnecessary 48h weather chart updates

### Fixed
- Excessive weather requests when cached data is missing
- Offline operation after incomplete app updates
- Agnihotra times after small changes in location
- Map selection beyond the international date line
- Weather time handling during daylight saving time transitions

## [1.1.8.159] - 2026-12-24

### Added
- Weather trend analysis now also displayed on dial with icon

### Fixed
- Weather analysis and singularities were not rounded to whole degrees prior to the analysis

## [1.1.8.150] - 2026-12-12

### Changed
- Data page builds faster and only once when opened

### Fixed
- Weather now rebuilds cleanly after location or time zone changes
 Status log on page 4 now also works on direct start
- Openmet ICON-D2 missing unused weather data now don't hinder weather display

## [1.1.8.146] - 2026-11-23

### Changed
- Fresh marker for weather on dial moved to current temperature

### Fixed
- Automatic language selection now chooses English instead of German, when no local translation is available 

## [1.1.8.135] - 2026-11-20

### Added
- Optional compass display (bearing line or dot)

### Changed
- Texts updated
- Phenology-r1 now has 60km instead of 50km radius (which prioritises more local results). The begin of the seasons is now saved to prevent later changed because of range switches
- Compass line is now striped
- Snow and heavy rain symbols have been standardised between long-term and short-term weather forecasts #1.1.8.117
- Status log weather added, 48h weather stronger day lines, first line normal #1.1.8.122
- Code simplified #1.1.8.132

### Fixed
- Weather analytics better detects already running weather changes

## [1.1.8.67] - 2026-11-12

### Added
- Welcome popup now has a guided time travel option 

### Changed
- Centralisations in fetch handling #1.1.8.55
- Light seasons 1+3 are now **`↑`** and **`↓`** instead of Wax and Wan #1.1.8.62

## [1.1.8.47] - 2026-11-10 (Phenology & own rules)

### Added
- Phenology: Display of the 10 phenological seasons with data from DWD (currently only for Germany, subdivided into seven areas) #1.1.8.15
- Weather singularities: support for individual rules/mods added on page 2. More info in [Wiki](https://github.com/gaxmann/gordonssunclock/wiki/Weather-Singularities) #1.1.8.15
- Second layer of local phenology checks for area of 50, 100 and 150 km around the local position provided more precise data and concrete a starting date with progress display in percentage #1.1.8.35

### Changed
- Moon shadow border is now lighter when Moon is <=25% illuminated
- Stars 10% bigger #1.1.8.47

## [1.1.7.118] - 2026-11-07 (Weather singularities)

### Added
- Weather singularity surveillance with mod support. Currently only Germany has active rules: e.g. Schafskälte, Hochwinter, Spätwinter, Altweibersommer, etc.. People can send me mods via email or Github
- Automatic weather analysis now also states rain and snow as text. **Weather analysis** is NOT weather singularities. Analysis works without needing rule sets

### Changed
- Weather history now fetched data less frequently
- Moon image gets brighter near new Moon so that it still "shines"

### Fixed
- Many small bug fixes
- Openmet snowfall normalised with *10/7 for rain equivalent

## [1.1.7.82] - 2026-11-04 (New light seasons)

### Changed
- Moon is displayed more naturally during daytime (without the border around it rather than the border around the shadow)
- Light seasons now have 12 instead of 8 phases (4x3). The notation has changed from `Ϟ4b·65` to `D2·65` (e.g. D for dark)
- 8% larger font on pages 1-4

### Fixed
- On the data page light season date overview wasn't flipped for the south hemisphere
- Above 90° the colour continues to change
- Many small bug fixes

## [1.1.7.63] - 2026-10-31 (New projection and Moon date year change notation)

### Added
- Projection changed from rectangle to ellipse: New dial projection that better displays the equatorial locations and is better on desktop (old projection is still available in settings/3. Appearance)

### Changed
- The solar seam between years in the moon calendar now has a name and explicit notation: For a year-boundary section without a full moon, Π·y (p/z) is used

### Fixed
- Several bug fixes: historical years 1–99, wake lock, redundant calculations and requests
- Translation mistakes fixed in several langs

> ##### [1.1.7.19] - Projektion V2d (stretched 2c)  
> ##### [1.1.7.18] - Projektion V2b (azi optimiert, höher)  
> ##### [1.1.7.17] - Projektion V2c (gerade, näher an V2)  
> ##### [1.1.7.10] - Projektion V2 (stereographisch)  

## [1.1.6.19] - 2026-10-26 (Performance optimisations) ⚡

### Added
- Performance optimisations regardings the previous two release series (moon sky brightness, terminator shadow, tooltips data page, date and day border calculations) 
- 48 weather diagram: Now marker has changed, grey overlay now stops at the last passed hour instead of day
- Cache key in app changed from gpscode to .2f/.2f. Also height cache key wasn't aligned with the python implementation

## [1.1.5.154] - 2026-10-24 (4h weather)

### Added
- 4h weather forecast on dial. Current temperature moved to the right above the new 4h display (now only daily data on the left)
- Check whether the meteor shower has good visibility at least for 2 hours, then display the radiant in red during the whole period to draw more attention to this event
- 48h weather diagram now also shows sky clarity for star gazing prospects
- Favourite location management: using `.set PLACE_NAME` and `.del PLACE_NAME` 
- `.upd PLACE` is NOT part of the new favourite system. It rather reloads geocode and elevation data from OSM for a location, available via OSM (only needed if some error occurred and the data is incorrect)

### Fixed
- Temporal hour calculation for polar nights

### Removed
- Display of sky clarity throughout the night in 4 segments
- Red marker on sky clarity indicator when a favourable meteor period coincides with a favourable sky clearness 

## [1.1.5.63] - 2026-10-19

### Added
- Persistent storage

### Changed
- Full moon shown now within 12.5h instead of 12.33h
- Full moon now has an additional terminator line to make current phase easy to read

## [1.1.5.45] - 2026-10-18 (Better moon)

### Added
- Daylight moon now has a more realistic invisible "shadow"
- Night moon now brightens the sky (best seen at full moon)
- New terser version
- Polski added

### Fixed
- Error with weather and DST 

## [1.1.4.74] - 2026-10-12 (Moon halo)

### Added
- Phase-aware Moon halo in photo design
- Sun img is 10% brighter to compensator for dynamic sky

### Fixed
- Solcal cache and latitude handling
- Overlapping GPS requests, wake restarts and outdated timezone updates
- Texts updated: explanations added 

## [1.1.4.49] - 2026-09-25 (New gpscode & mooncal)

### Added
- Languages 日本語 and Bahasa Indonesia added 
 
### Changed
- Location code changed to 2 chars instead of 3 with better resolution
- Definition of Moon calendar month changed. New moon is now the last day in the month not the first

## [1.1.4.25] - 2026-09-16 (New sky)

### Added
- New sky colours and below horizont colour change
- Location code now is printed on the data page together with a fresh-sign if applicable

### Changed
- Wetter-online radar now worldwide
- Texts updated

### Fixed
- Weather data on dial were sometimes cut off because of wrong canvas length calculation
- Font and diagram sizes 
- Chromium r2l didn't work with العربية
- After Chromium update GPS went stale and didn't refresh 
- When no GPS fix it now waits for 2 min
- Error with twilight dial creation, solcal cache handling, data page update overhead, service-worker reload handling fixed
- Below horizont now starts at 0° instead of -0.2667°, because of sunrise correction (from "Graphical rise/set" 26-06-03)

## [1.1.3.127] - 2026-09-11 

### Added
- 9d weather diagram now also has tooltips on the sun rectangles
- Agnihotra times shown on dial like in the py app
- automatic entry for language comes back

### Changed
- Manifest now starts app in fullscreen (if supported). New margins for weather and data. The logic of the fullscr buttons and the wall clock mode and display time checkbox are adjusted accordingly

## [1.1.3.107] - 2026-09-06 

### Added
- Option to display temporal hours at night instead of night watches #1.1.3.89
- Tooltip for the 48h sun diagramm for hourly temperature

### Changed
- 48h weather chart now always shows 72 hours of weather (including yesterday) instead of just whole days
- Minify to Terser #1.1.3.93
- Stopped google autotranslation of page (which didn't work propperly because of refreshes)

### Fixed
- Moon had a light border at night #101

## [1.1.3.83] - 2026-08-29 (Update logic)

### Fixed
- After version update the app now returns to the currently viewed page
- After resume the timers now get restarted correctly
- The new Play Store apk now has matching fingerprints and correctly finds TWA provider (address line is now hidden)

## [1.1.3.74] - 2026-08-26 (Auto-translation removed)

### Added
- Auto translate function removed. We now have 13 languages: Türkçe (tr), Čeština (cs), Magyar (hu) added. All php auto translate functionality removed; there are not enough changes anymore to justify it. Replacements raw to ready integrated into JS (incl. hyphenation) #1.1.3.3
- 9d weather diagramm now has a button to switch the view to the past week
- PP moved on /info/privacy #1.1.3.30
- Rise/set: Opposite sky is now blue instead of orange #1.1.3.72

### Fixed
- Solcal now has the correct month lengths (29–31–31 | 31–32–31 | 31–31–30 | 29–30–29/30) to better fit the condition: astronomical fix point on 16th or 17th and light season start on 1st or last day of the month #1.1.3.34
- Moon shadow was not round #1.1.3.46
- PWA name localised

## [1.1.2.34] - 2026-08-21

### Changed
- Twilight colour optimised #1.1.2.34
- PWA score optimised: html caching, lazy loading, landscape screenshot added #1.1.2.30

## [1.1.2.26] - 2026-08-19 (Sky colours) 🔥

### Added
- Sky now changes with sun rise/set. Sun now glows at day #1.1.2.1
- Infopages now in all 10 languages #1.1.1.65
- [Numpad navigation](https://github.com/gaxmann/gordonssunclock/wiki/Numpad-navigation) added #1.1.2.19

### Fixed
- The orbits are now free of rounding steps #1.1.1.62
- Hour markers for historical GMT offsets with second differences #1.1.2.19
- True local mean time for historical zones whose offsets are not whole 5-minute increments #1.1.2.22
- Chrome system backbutton now quits app #1.1.2.24
- Darkmode earth was black instead of darkgrey #1.1.2.25
- Star names in photodesign are now smaller #1.1.2.26
  
## [1.1.1.57] - 2026-08-13

### Added
- Entered [Microsoft store](https://apps.microsoft.com/detail/9nlrqrwfd26v) and [PWA Directory](https://pwa.directory/directory/astronomical-clock)

### Fixed
- Wall clock mode and always improved 

## [1.1.1.51] - 2026-08-11 (Arabic language)

### Added
- Language العربية added

### Fixed
- Meteor viewing area was painted over the moon 

## [1.1.1.30] - 2026-08-09 (Weather View) ✨

### Added
- New Weather Analysis, bringing the 2016 "Weather Clock" concept into Astronomical Clock #1.1.1.1
- Shortcut to weather page: https://sky12.de/?pg=1
- Brightnesses of planets are now shown (missing APK feature) #1.1.1.14
- Planets now also glow at night
- In Fullscreen mode reset of the clock after 5 min: back to dial, zoom off, time control off
- Code optimised
- Weather diagrams are bigger on large devices

### Fixed
- Some years didn't have solar data (e.g. 1971) #1.1.1.4
- New weather diagramm now stays visible even when location has changed but no new data were loaded; of course the "fresh sign" disappears #1.1.1.22
- GPS coordinates error handling #1.1.1.30

## [1.0.5.98] - 2026-08-02 (9d weather)

### Added
- Code optimised #1.0.5.83
- 7d weather now shows separate snowfall
- 9d(+2d) weather instead of 10d. Now with sunshine duration, precipitation bars, a revised temperature grid, and improved week and edge rendering. Dry and windstill icons added. Day-1 and day+9 are now additionally drawn, so half of the line is still shown #1.0.5.74
- Last missing element for telescope design: unobtrusive circle as representation of meteor radiants instead of square symbol #1.0.5.90
- Improved visual detection of shooting stars (considering meteor strength and moon position and illumination)
- Português, Italiano and हिन्दी added (because autotr isn't working too well)

### Fixed
- Openmet: precip now correctly is precip instead of rain
- Star cores are now 10% smaller (too big on Tablets) 

## [1.0.5.23] - 2026-07-31

### Added
- 10-day weather forecast with minimum and maximum temperature graph
- Snow support for weather forecasts

### Fixed
- "rain" value was without snow, changed to precipation

## [1.0.5.7] - 2026-07-29 (7d weather)

### Added
- Weather 7-day trend preview with temperature ranges and rain and wind indicators in one line #1.0.5.1
- In timecontrol time on data page now stops correctly, no Agni-fresh sign during timecontrol #1.0.5.7

## [1.0.4.12] - 2026-07-26 (Improved zoom)

### Added
- Improved zoom: more efficient dial creation, sharper rendering, and higher maximum zoom #1.0.4.1
- Star height markers optimised (for zoom) #1.0.4.7
- Network timeout 5s #1.0.4.12
- Bug fixes (solc memory leak)

## [1.0.3.78] - 2026-07-24

### Changed
- Weather diagram now uses continuous scaling and better min/max handling #1.0.3.67
- Js built now with esbuild instead of Terser

## [1.0.3.53] - 2026-07-19

### Added
- Persistent location and altitude cache added 

## [1.0.3.46] - 2026-07-18

### Added
- Link to rain radar displayed when it rains
- Only stars that are sometimes visible will be displayed

## [1.0.3.38] - 2026-07-16 (Realistic stars)

### Added
- Stars in the Telescope design are now realistic instead of symbolic: B-V based colours, magnitude-scaled cores, dark/light mode differences
- Original greyscale design added, bug fixes
- 12 more stars added

## [1.0.2.20] - 2026-07-14 (Reduced complexity)

### Changed
- Reduced complexity: Removed unnecessary sky-position caches and global geometry state
- Bug fixes: Prevented a duplicate startup render when a saved automatic location has no valid fix. Simplified startup, background refresh handling. Weather hidden in time control mode
 
## [1.0.2.14] - 2026-07-12 (Performance update) ⚡

### Changed
- Speed optimisations: Solcal, orbit, refresh, startup, weather metadata, and resize

## [1.0.2.13] - 2026-07-12 (Bug fixes)

### Fixed
- Altitudes below the horizon were not correctly compensated by JS Astronomy library for using no refraction below -1° #1.0.1.79
- Bug fixes #1.0.1.70
- Favicon as png
- A lot of small bug fixes regarding the translation from py to js

## [1.0.1.62] - 2026-07-04 (Compacted files)

### Changed
- Code compacted from 480kB to 220kB
- Images compacted from 1MB to 130kB

## [1.0.1.48] - 2026-07-03 (Weather overview)

### Added
- Weather functionality added (on dial #1.0.1.15) and on data page #1.0.1.37
- Autotranslation languages added
- Functionality now mainly matches the APK

## [1.0.0.5] - 2026-06-30 (First published)

### Added
- Time control added to move the clock forward and backward in time
- Code optimised
- /info/ pages added

### Fixed
- Images lost alpha channel

---

> ## [0.9.0.50] - 2026-06-29
> 
> ### Added
> - Restructured. File size reduced by half through increased use of system fonts and WOFF2 compression
> - CSS restructured
> 
> ## [0.9.0.3] - 2026-06-27
> 
> ### Added
> - Dial and pages now match the APK
> - Some features are still missing, e.g. Time control, Design selection, Weather, Alarms
> 
> ## [0.0.1.40] - 2026-06-24
> 
> ### Added
> - The dial is working

---

> *All notable changes to this project will be documented in this file (tags: Added, Changed, Deprecated, Removed, Fixed, Security). The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html) plus a revision number. - Risk-based categorisation applies: **Added** introduces the highest risk of new errors, **Changed** usually stabilises behaviour, **Fixed** improves stability.*

---
