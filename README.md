# WalkingBird — TIU Campus Navigator

WalkingBird is the Android-first campus navigation project for the University of Rwanda's Gikondo Campus, Kigali.

## Current project status

- [x] Confirm the target campus: UR Gikondo Campus.
- [x] Confirm repository access.
- [x] Locate a public government planning document that marks the Gikondo campus planning boundary (Kigali Master Plan, 2018; Figure 4.77).
- [ ] Obtain a current, detailed Gikondo campus site plan showing individual buildings, gates and pedestrian paths.
- [ ] Trace and verify the outdoor 2D vector map.
- [ ] Add searchable destinations and pedestrian routing.
- [ ] Add GPS location display and offline map data.
- [ ] Package the Android application and publish a test APK through GitHub Actions.

## Mapping accuracy

The public planning document currently located is not a detailed building-level campus map. It shows the Gikondo campus planning area, but does not provide a reliable, current inventory of building footprints, entrances or walkable paths. Those details must be traced from a current campus site plan or verified aerial imagery; they will not be invented.

## Planned technical direction

- React + TypeScript for the application UI.
- A custom SVG/vector campus map and structured map data.
- Graph-based pedestrian routing over verified paths.
- Capacitor Android packaging.
- GPS-based outdoor location in the first release.
- Offline caching for the map and destination data.

## Map source lead

Government of Rwanda, Kigali Master Plan — Analysis & Vision, Figure 4.77, “Planning Areas for Nyarugenge and Gikondo Campus of UR” (May 2018 map reference):
https://www.bpmis.gov.rw/asset_uplds/kigali_master_plan/1_Kigali%20Master%20Plan_Analysis%20%26%20VisionLowRes.pdf#page=122

This is a planning-boundary reference only, not a building-level navigation map.

## What is needed to complete the real campus map

A current Gikondo campus site plan, a clear full-campus aerial/satellite screenshot, or a campus-provided map with building labels and paths. Building floor plans can be added after the outdoor map is established.
