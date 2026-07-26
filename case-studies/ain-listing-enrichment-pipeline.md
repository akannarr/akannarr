# Case Study: Marketplace Listing Enrichment Pipeline

## Overview

Designed and implemented a low-code data pipeline that moves marketplace listing observations into a structured market-intelligence database for medical aesthetic equipment.

This public case study intentionally excludes proprietary source configurations, credentials, commercial valuation logic, and live marketplace data.

## Business problem

Medical aesthetic equipment listings are fragmented across marketplaces and frequently use inconsistent manufacturer names, model names, pricing formats, and condition descriptions. Manual processing creates delays, duplicate records, and weak reporting inputs.

## Solution

Built a staged workflow that:

1. Collects marketplace listing observations through a web-data collection service.
2. Retrieves the resulting dataset through n8n.
3. Normalizes listing fields with JavaScript transformation logic.
4. Routes unverified manufacturer and model text into safe raw fields.
5. Creates standardized records in a Baserow operational database.
6. Preserves the source URL and original listing information for traceability.

## Architecture

`Marketplace source → Apify → n8n → normalization and validation → Baserow Raw Listings`

## Key implementation decisions

- Separated raw manufacturer and model text from linked reference-table fields.
- Treated Baserow as the operational system of record.
- Preserved source values instead of silently forcing uncertain entity matches.
- Used controlled test records before expanding the data-collection scope.
- Kept credentials and proprietary extraction rules outside the public repository.

## Tools

- Apify
- n8n
- Baserow
- JavaScript
- GitHub
- Notion
- Todoist

## Result

A controlled test successfully created a new Raw Listings record in Baserow through the integrated workflow. The pipeline now provides a working foundation for future AI enrichment, entity matching, price intelligence, valuation analysis, and market reporting.

## Skills demonstrated

- Workflow automation
- Data-pipeline design
- API and platform integration
- Data normalization
- Database mapping
- Troubleshooting and validation
- Technical documentation
- Privacy-conscious system design

## Next phase

- Complete regression validation for the source-specific extractor.
- Add duplicate detection and stronger quality gates.
- Add confidence-based manufacturer and model matching.
- Introduce repeatable operating metrics for completeness, freshness, and run success.
