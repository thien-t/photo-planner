# Photo Planner

A personal photo-planning web app (PWA) for the owner's iPhone, hosted free on
GitHub Pages at https://thien-t.github.io/photo-planner/ and added to the Home
Screen.

## Rules that always apply

- No paid APIs and no accounts.
- This repository is public. Never commit private data or keys. That includes
  real saved spots, export files and the owner's location.
- Work anywhere in the world. Default to the phone's GPS location, and let the
  user search for or pin any other place.
- Show times in the pinned location's own time zone, including daylight saving,
  not the phone's time zone.
- Work out the magnetic-to-true north correction per location. Never hard-code it.
- Sun times and saved spots must work offline. Map and forecast must fail
  gracefully.
- Store saved spots only on the phone, with export/import as a backup.
- Ask for motion and camera permission from a button tap.
- Do not use WebXR.
- Keep the interface dark, one-handed and simple.

## Gear

- Camera: Sony a6700 (APS-C, 23.3 x 15.5 mm sensor)
- Lenses: Viltrox 26mm f/2.8, Sony 16-55mm f/2.8

## Stages

Build in this order. Stop after each stage so the owner can test on their phone,
and do not start the next stage until they say so.

1. **Sun**: position, sunrise/sunset, golden and blue hour for any date and
   place. Use Astronomy Engine. Add tests against published times for the Gold
   Coast, Sydney, Ho Chi Minh City and London.
2. **Map**: pin a spot, show sun direction lines with a time slider, and a
   field-of-view cone for the chosen lens. Save spots with notes, grouped by area
   or trip.
3. **Framing**: live rear camera with a crop frame for 16, 26, 35 and 55mm, in
   photo 3:2, video 16:9 and vertical 9:16. Include a calibration setting for the
   phone camera's real field of view.
4. **AR**: draw the sun's path over the camera view using motion sensors. Let the
   user tap the real sun or a known landmark to fix compass error.
5. **Best times**: the user picks a spot, shot type (portrait, sunset,
   silhouette) and direction. Rank time slots by sun angle and Open-Meteo cloud
   forecast, with a one-line reason for each.

## Working with the owner

- The owner is not an experienced developer. Explain things in plain English.
- After each stage, open a pull request, then tell them exactly what to click to
  merge it, update the live site, and test it on their iPhone.

## Known pitfalls (checked December 2026)

- `webkitCompassHeading` is **magnetic** north (WebKit fills it from
  `CLHeading.magneticHeading`), so the declination correction must be added.
- Small offline time zone lookups are wrong near borders.
  `@photostructure/tz-lookup` 11.8.0 puts Springbrook, in the Gold Coast
  hinterland, on Sydney time, one hour out in summer. Do not rely on it alone.
- The World Magnetic Model 2025 is valid until the end of 2029.
- Safari and the Home Screen app keep separate storage, and removing the Home
  Screen icon deletes its data.
- iPhone web apps cannot lock screen rotation, so layouts must handle both ways up.
- iOS may switch rear lenses by itself, which changes the field of view.
- Nominatim place search: at most 1 request per second and no search-as-you-type.
- Open-Meteo forecasts reach 16 days at most, and credit is required.
