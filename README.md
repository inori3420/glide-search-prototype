# Glide Search Prototype

Interactive prototype of the Custom Search Bar, two options built from the Figma frames:
Option A (search modal) and Option B (mega panel).

- Results are grouped as Countries, Regions, Subcategories, Products, Pages. The search panel shows up to 3 rows per group (5 for Products); "See all results" opens the Results page, which lists everything with one tab per group.
- Switch option, viewport and sample queries in the top bar.
- Preset states via query string, e.g. `?opt=B&dev=mobile&q=indo`, `?q=indo&view=results&tab=page` (A = search modal, B = mega panel).
- Text uses only the text styles defined in the Figma file.

Countries, regions and subcategories follow the CMS lists (47 / 66 / 26 published items; region parent countries are inferred from the names). Products, journal titles and most photos are sample content; Indonesian region photos come from glidesurf.travel.
