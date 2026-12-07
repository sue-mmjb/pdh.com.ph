# assets/

PDH-supplied brand files and photos only. No stock photos, no AI-generated images of people, nothing hotlinked from pdh.com.ph.

- `pdh-logo-horizontal.png` — header lockup on teal (from PDH's current site header). Served from `public/brand/`.
- `pdh-logo-official-2048.jpg` — official square logo. Resized copies in `public/brand/` and used for the favicon, touch icon and social image.
- `services/` — 31 department and facility photos cropped from screenshots of PDH's Our Services page, supplied by Sue on 26 Nov 2026 (about 430 px wide). Served from `public/services/`; paths are in `src/data/services.json` and `src/data/rooms.json`.
- `rooms/` — 20 room photos (Ward, Semi-private, Private, Suite, Isolation; four each) cropped from phone screenshots of PDH's Our Services page, supplied by Sue on 25 Nov 2026. Screen-capture quality (831×302). Served from `public/rooms/`; paths and alt text are in `src/data/rooms.json`. `rooms/soon-to-open.png` is PDH's own "Soon to open" banner (supplied by Sue, 26 Nov 2026), shown on the Premium Labor Room card.

- `photos/pdh-facade-source.webp` — building façade from PDH's homepage slider (909×489, supplied by Sue 25 Nov 2026). Used as the homepage hero photo; a higher-resolution original from PDH would sharpen it on desktop.

- `photos/` and `hmo/` — PDH's own images copied from the current site's media library (pdh.com.ph/wp-content/uploads), used across the pages. Nothing is hotlinked.

Still needed from PDH: a transparent-background logo (SVG or PNG), full-resolution originals of the room photos, and photos of the departments that still show illustrations.
Suggested photo names: `hero-facade.jpg`, `er-entrance.jpg`, `room-private.jpg`, `room-suite.jpg`, `lab.jpg`, `radiology.jpg`.
- `about/` — five barangay partnership photos (Sun Valley, San Antonio, Upper Bicutan, Napindan, Moonwalk) and the five Core Values photos, cropped from phone screenshots of PDH's About Us page supplied by Sue. Screen-capture quality. Served from `public/about/`; paths and alt text are in `src/data/site.json`.
- `hero-lobby.jpg` — the PDH lobby and Information desk, supplied by Sue on 7 Dec 2026; the homepage hero (`public/photos/hero-lobby.webp`).
