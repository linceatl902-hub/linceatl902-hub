# StructData Lab

StructData Lab builds deterministic compliance audit engines and structured B2B data APIs for EU statutory regulations and the architecture, engineering, and construction (AEC) sector.

## Distribution channels

- Apify Store (Pay-Per-Event and MCP server endpoints): https://apify.com/structdata_lab
- RapidAPI Hub (REST API subscriptions): https://rapidapi.com/linceatl902hub/api/eu-clp-2027-sds-pdf-echa-ufi-compliance-auditor
- n8n community node repository: https://github.com/linceatl902-hub/n8n-nodes-structdata-compliance

## Statutory compliance engines

| Product | Scope | Live endpoints |
| :--- | :--- | :--- |
| EU CLP-2027 & GHS SDS 16-Section PDF & ECHA UFI Auditor | Parses 16-section chemical Safety Data Sheet PDFs with verbatim page anchors, verifies 74-bit ECHA UFI checksums and VAT country codes offline, checks Section 3 100% BOM bounds and CLP 2023/707 + 2024/2865 EUH codes, and cross-checks Section 2 GHS vs. Section 14 UN transport classes. | [Apify Store](https://apify.com/structdata_lab/eu-clp-sds-ufi-auditor) / [RapidAPI](https://rapidapi.com/linceatl902hub/api/eu-clp-2027-sds-pdf-echa-ufi-compliance-auditor) |
| EUDR Deforestation V3/V4 & TRACES Geometry Auditor | Audits plot GeoJSON geometries against EU Deforestation Regulation (2023/1115) 2020 baseline forest masks, WGS84 6-decimal precision rules, polygon topology, and EU TRACES NT payload limits. | [Apify Store](https://apify.com/structdata_lab/eudr-traces-deforestation-auditor) |

## AEC and green-building data APIs

| Product | Scope | Apify Store |
| :--- | :--- | :--- |
| Autodesk App Store & Marketplace Leads Scraper | Extracts publisher profiles, CAD/BIM plugin metadata, compatibility matrices, pricing, and support contacts across AutoCAD, Revit, Inventor, Fusion, Maya, and 3ds Max listings. | [autodesk-app-store-scraper](https://apify.com/structdata_lab/autodesk-app-store-scraper) |
| SketchUp Extension Warehouse Leads Scraper | Extracts extension developer contacts, version histories, SketchUp compatibility, category tags, and install metrics. | [sketchup-extension-warehouse-scraper](https://apify.com/structdata_lab/sketchup-extension-warehouse-scraper) |
| EPD Green Building Products & Leads Scraper | Extracts verified Environmental Product Declarations (EN 15804 / ISO 14025), PCR metadata, validity dates, manufacturer details, and PDF links from the International EPD System. | [environdec-epd-scraper](https://apify.com/structdata_lab/environdec-epd-scraper) |
| GreenBook Live & BREEAM Directory Scraper | Extracts BRE Global certified environmental products, BREEAM/BES 6001/ISO 14001 certificate numbers, company profiles, and country listings. | [breeam-greenbook-live-scraper](https://apify.com/structdata_lab/breeam-greenbook-live-scraper) |
