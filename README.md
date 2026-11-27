# Glide Search Prototype

Interactive prototype of the Custom Search Bar, all four options built from the Figma frames:
A (inline dropdown under the header field), B (search modal), C (mega panel), D (full-screen search).

- Results are grouped as Countries, Regions, Subcategories, Products, Pages. The search panel shows up to 3 rows per group (5 for Products); "See all results" opens the Results page, which lists everything with one tab per group.
- Switch option, viewport and sample queries in the top bar.
- Preset states via query string, e.g. `?opt=D&dev=mobile&q=indo`, `?q=indo&view=results&tab=page`.

Countries, regions and subcategories follow the CMS lists (47 / 66 / 26 published items; region parent countries are inferred from the names). Products, photos and journal titles are sample content.
