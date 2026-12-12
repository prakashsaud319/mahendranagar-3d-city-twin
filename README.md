# Mahendranagar 3D City Twin

Built by **Prakash Saud** — B.Arch. student at Far-Western University, Mahendranagar, Nepal. Portfolio: https://www.saudprakash.com.np · LinkedIn: https://www.linkedin.com/in/prakashsaud

An interactive 3D digital twin of Mahendranagar (Bhimdatta), Kanchanpur, built on **real OpenStreetMap data** — the city where I study architecture and map with Far Western University YouthMappers.

> Building footprints © OpenStreetMap contributors. Heights modelled where untagged — not survey data.

## Real data, not a stylised toy

Fetched from OpenStreetMap (Overpass API) and embedded in the page:

- **33,989 real building footprints** extruded from their actual OSM polygons (bbox lat 28.93–29.00, lon 80.13–80.23); heights from OSM tags where present, otherwise modelled by type/footprint and labelled modelled
- **1,620 real roads** with width by class, including the correctly placed Mahendra Highway (NH01)
- **596 waterways + 404 land-use polygons**
- **Mahakali River in its true position** — rendered from its real OSM multipolygon, several kilometres west/northwest of the city on the India border
- **Landmarks at real OSM coordinates** — Far-Western University School of Engineering, Mahakali Zonal Hospital, Bus Station, Bhimdatta Municipality Office, Airport, Highway, River

## What it does

Open `index.html` in any browser:

- **Orbit, zoom and pan** the real city; autos drive the actual highway geometry
- **Clickable landmark labels** with info panels and camera fly-to; labels declutter against UI panels on phone and desktop
- **Sun slider + winter/summer toggle** — real solar-position math; shadows swing west in the morning, east in the evening, longer in winter
- **Layer toggles** — labels, trees, traffic, X-ray wireframe
- **Guided tour** through every landmark
- **English / नेपाली toggle**

## Why

Far-Western Nepal rarely appears in 3D city models. This twin connects my architecture studies, GIS/OpenStreetMap mapping and sun/shadow analysis into one explorable model of my own city — a starting point for planning conversations, not a survey product.

## Related projects

- [SunPath Nepal](https://github.com/prakashsaud319/sunpath-nepal) — sun & shadow planner for homes
- [Ghar Design Studio](https://github.com/prakashsaud319/ghar-design-studio) — Nepali home floor-plan generator
- [Sajilo Sawari](https://github.com/prakashsaud319/sajilo-sawari) — auto-rickshaw ride-hailing for Mahendranagar & Dhangadhi
- [MeshLink](https://github.com/prakashsaud319/meshlink-offline-disaster-messaging) — offline disaster mesh messaging

## Author

Prakash Saud — B.Arch. student, Far-Western University, Mahendranagar, Nepal.
Portfolio: https://www.saudprakash.com.np · LinkedIn: https://www.linkedin.com/in/prakashsaud · GitHub: https://github.com/prakashsaud319
