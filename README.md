# StructData Lab

StructData Lab builds deterministic EU statutory compliance audit engines and structured AEC / green-building B2B data APIs, mirrored 1:1 across Apify Store and RapidAPI Hub.

## Distribution channels

- Apify Store (Pay-Per-Event and MCP server endpoints): https://apify.com/structdata_lab
- RapidAPI Hub (Monthly API subscriptions): https://rapidapi.com/user/linceatl902hub
- npm / n8n community node (
8n-nodes-structdata-compliance): https://www.npmjs.com/package/n8n-nodes-structdata-compliance

## Statutory compliance engines

| Product | Scope | Apify Store | RapidAPI Hub |
| :--- | :--- | :--- | :--- |
| EU CLP-2027 & GHS SDS 16-Section PDF & ECHA UFI Auditor | Parses 16-section chemical Safety Data Sheet PDFs with verbatim page anchors, verifies 74-bit ECHA UFI checksums and VAT country codes offline, checks Section 3 100% BOM bounds and CLP 2023/707 + 2024/2865 EUH codes, and cross-checks Section 2 GHS vs. Section 14 UN transport classes. | [eu-clp-sds-ufi-auditor](https://apify.com/structdata_lab/eu-clp-sds-ufi-auditor) | [RapidAPI Listing](https://rapidapi.com/linceatl902hub/api/eu-clp-2027-sds-pdf-echa-ufi-compliance-auditor) |
| EUDR Deforestation V3/V4 & TRACES Geometry Auditor | Audits plot GeoJSON/KML/CSV geometries against EU Deforestation Regulation (2023/1115) JRC V3/V4 2020 baseline forest masks, Hansen post-2020 canopy loss, WGS84 6-decimal precision rules, and EU TRACES NT payload limits. | [eudr-traces-deforestation-auditor](https://apify.com/structdata_lab/eudr-traces-deforestation-auditor) | [RapidAPI Listing](https://rapidapi.com/linceatl902hub/api/eudr-deforestation-v3-v4-traces-geometry-auditor) |

## AEC and green-building data APIs

| Product | Scope | Apify Store | RapidAPI Hub |
| :--- | :--- | :--- | :--- |
| Autodesk App Store & Marketplace Leads API | Extracts publisher profiles, CAD/BIM plugin metadata, compatibility matrices, pricing, and verified publisher contacts across Revit, AutoCAD, Civil 3D, Inventor, Fusion, Navisworks, 3ds Max, and Maya. | [autodesk-app-store-scraper](https://apify.com/structdata_lab/autodesk-app-store-scraper) | [RapidAPI Listing](https://rapidapi.com/linceatl902hub/api/autodesk-app-store-bim-plugin-vendor-leads-api) |
| SketchUp Extension Warehouse Leads API | Extracts extension developer contacts, version and OS compatibility, categories, pricing models, and install popularity metrics. | [sketchup-extension-warehouse-scraper](https://apify.com/structdata_lab/sketchup-extension-warehouse-scraper) | [RapidAPI Listing](https://rapidapi.com/linceatl902hub/api/sketchup-extension-warehouse-developer-leads-api) |
| EPD Green Building Products & LCA Consultants API | Queries 25,000+ EN 15804 / ISO 14025 Environmental Product Declarations, 5-year renewal windows, PDF links, manufacturer contacts, and 2,100+ global LCA consultancy firms from Environdec. | [environdec-epd-scraper](https://apify.com/structdata_lab/environdec-epd-scraper) | [RapidAPI Listing](https://rapidapi.com/linceatl902hub/api/epd-green-building-products-lca-consultants-api) |
| GreenBook Live & BREEAM Certified Directory API | Searches 55,000+ BREEAM certified buildings, BRE EN 15804 construction EPDs, and BES 6001 responsible sourcing certificates with ratings, ISO expiry windows, and direct certificate PDF links. | [breeam-greenbook-live-scraper](https://apify.com/structdata_lab/breeam-greenbook-live-scraper) | [RapidAPI Listing](https://rapidapi.com/linceatl902hub/api/greenbook-live-breeam-certified-directory-api) |
