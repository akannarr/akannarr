# Case Study: Marketplace Listing Enrichment Pipeline

## Executive Summary

Designed and validated a low-code pipeline that transforms fragmented marketplace observations into structured medical-aesthetic equipment records.

**Architecture:** `Marketplace source → Apify → n8n → JavaScript normalization → Baserow`

**Outcome:** A controlled end-to-end test successfully created a new Raw Listings record in the operational database while preserving source traceability and uncertain manufacturer/model values for later review.

> This public case study excludes proprietary source configurations, credentials, live marketplace data, and commercial valuation logic.

## Business Problem

Medical-aesthetic equipment listings are distributed across marketplaces and frequently contain inconsistent:

- Manufacturer and model naming
- Price formats
- Equipment-condition descriptions
- Listing types
- Seller information
- Location details
- Product classifications

Manual processing is slow and makes duplicates, incorrect entity matching, and weak reporting more likely.

## My Role

I designed the workflow, mapped the operational fields, configured the platform connections, tested the data path, diagnosed integration failures, and documented the release requirements.

The work combined business-process design with hands-on implementation across data collection, automation, database mapping, validation, and governance.

## Solution

The workflow:

1. Collects a controlled set of marketplace observations through Apify.
2. Retrieves the resulting dataset in n8n.
3. Normalizes fields with JavaScript transformation logic.
4. Converts numeric and text values into database-compatible formats.
5. Routes uncertain manufacturer and model values into raw-text fields.
6. Creates structured records in Baserow.
7. Preserves the original source URL and listing evidence for traceability.

## Key Technical Decisions

### Preserve uncertainty instead of forcing a match

Early tests failed when unverified model names were written directly into linked reference-table fields. I separated raw manufacturer and model text from verified relationships. This allowed the record to be stored without creating a false match.

### Make Baserow the operational system of record

The workflow uses Baserow for live listing records while GitHub holds technical assets, Notion holds operating documentation, and Todoist manages execution.

### Validate incrementally

I used controlled test records before expanding the crawler scope. Each integration was tested independently before the complete pipeline was executed.

### Separate public evidence from private implementation

The public portfolio documents the architecture, problem-solving and outcome. Source-specific extraction rules, credentials, commercial logic and raw datasets remain private.

## Problems Resolved

- Apify authentication and dataset-retrieval failures
- DNS and request-configuration errors
- Numeric field validation failures
- Linked-table manufacturer/model mismatches
- Newly added database fields not appearing immediately in workflow mappings
- Confusion between successful live workflows and older placeholder exports

## Tools

- Apify
- n8n
- Baserow
- JavaScript
- JSON
- GitHub
- Notion
- Todoist

## Result

The integrated workflow successfully created a new Baserow Raw Listings record during controlled testing. The solution now provides a validated foundation for:

- AI-assisted enrichment
- Confidence-based entity matching
- Duplicate detection
- Price intelligence
- Valuation analysis
- Market reporting

## Skills Demonstrated

- Workflow and systems architecture
- Business-requirement translation
- API and platform integration
- JavaScript data transformation
- Database-field mapping
- Root-cause troubleshooting
- Incremental validation
- Data provenance and governance
- Technical documentation

## Next Release Gates

- Complete regression validation for the source-specific extractor
- Add stronger duplicate and quality controls
- Establish completeness, freshness and run-success metrics
- Commit the sanitized working workflow export after credential review
