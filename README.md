# Dubai Deals Finder POC – Offer Discovery, Review, and Publishing Pipeline

> **Note**
> This repository is a public high-level showcase of the project architecture, workflow, and capabilities.  
> The production source code, internal logic, credentials, and client-specific implementation are private and are not published here.

---

## Overview

Dubai Deals Finder POC is a pipeline designed to discover, extract, review, and publish offers, promotions, and event-like deal signals from multiple public-facing sources.

The system collects raw content from:

- websites
- social media pages/posts
- news/articles
- Google Maps / Google Places enrichment

Then it transforms that raw content into structured offer candidates, sends them to a human review dashboard, and publishes approved offers into a static public-facing website.

![Approved offers displayed as cards on the public deals page](docs/review-dashboard.png)

*Visitors can browse approved offers and see the venue, category, and source on each card.*

### From Two Sources to One Offer

This example uses a fictional venue and offer.

| Stage | Illustrative example |
| --- | --- |
| Website listing | “Friday lunch at Example Café — AED 79 per person.” |
| Social post | “Join us this Friday for our AED 79 lunch at Example Café.” |
| Review queue | One lunch offer for AED 79 per person, with both sources available for the reviewer to check. |
| After approval | The offer is included once in the JSON export and appears on the public deals page. |

---

## What Problem It Solves

Promotions and deal signals are often scattered across multiple sources and formats.

This project was built to solve that by creating a unified workflow that:

1. collects deal signals from multiple channels
2. extracts structured candidate offers
3. supports human-in-the-loop validation
4. publishes approved offers into a clean public experience

---

## My Contributions

I was the sole developer of Dubai Deals Finder. I designed and built the full workflow, from collecting offers across multiple sources to publishing approved deals on a public website.

- **Offer extraction:** I built a Python pipeline that uses an LLM to extract offer details from websites, social posts, and news articles. I normalized the results, handled duplicate offers, and integrated Google Places to enrich venue records.
- **Human review:** I built the dashboard that lets reviewers compare each offer with its source and supporting screenshots before approving it.
- **Publishing:** I implemented the JSON export and built the static website that turns approved offers into browsable deal and venue pages.

---

## High-Level Workflow

```text
Collect raw signals
        ↓
Extract structured offers
        ↓
Review dashboard for human approval
        ↓
Approved offers export
        ↓
Static public website publishing
```

## Core Capabilities

### Multi-source collection

The pipeline aggregates content from:

- venue/brand websites
- social media posts
- news and editorial pages
- Google Maps / Google Places enrichment

### Structured offer extraction

Raw content is transformed into structured offer candidates such as:

- title
- summary
- venue
- source
- offer type
- validity window
- confidence score
- evidence images / screenshots

### Human review layer

A dedicated internal review dashboard allows manual validation before publishing.

Reviewers can inspect:

- extracted offers
- venue association
- screenshots / evidence
- enrichment details
- approval status

![Offer review dashboard showing source links, evidence images, and approval checkboxes](docs/deals-page.png)

*Reviewers can check the extracted details against the source and any available screenshots before approving an offer for publication.*

### Approval and export

Approved offers can be exported into structured JSON outputs for downstream publishing.

### Static public publishing

Approved data is published into static pages including:

- homepage
- deals listing
- deal detail pages
- venue pages
- category pages
- search page

### Google Maps enrichment

The pipeline enriches venues/offers with Google-derived metadata such as:

- address
- phone
- map link
- rating
- review count
- price range

## Example Data Flow

```text
Websites / Social / News / Google Maps
                ↓
         Raw collected content
                ↓
      Offer extraction + normalization
                ↓
        Deduplication / enrichment
                ↓
          Review dashboard queue
                ↓
             Human approval
                ↓
      Approved JSON + public website
```

## Public-Facing Output

The published static experience can include:

- deals list pages
- venue detail pages
- deal detail pages
- category views
- search experience

This enables a simple browsable front-end for approved offers without requiring a dynamic backend.

## Key Design Principles

- multi-source ingestion
- structured extraction from unstructured content
- human-in-the-loop validation
- static publishing for simplicity and speed
- modular pipeline stages
- enrichment-first presentation for better context

## Tech Stack

High-level stack used in this project:

- Python
- HTML / static site generation
- JSON outputs
- Google Maps / Places enrichment
- LLM-assisted extraction workflow

## Current Scope

This public repository reflects the current project scope at a high level.

Included in scope:

- websites
- social sources
- news/article sources
- Google Maps enrichment
- review dashboard workflow
- approved export flow
- public static publishing flow

## Repository Purpose

This repository exists as a public showcase of the product idea, workflow, and system design.

It is intended to demonstrate:

- the problem being solved
- the end-to-end pipeline
- the architecture and workflow
- the review/publishing model

It does not contain the private production implementation.

## Screenshots / Visuals

- Review Dashboard
- Public Deals Page
- Public Site Overview

## Collaboration / Contact

This public repository is intended as a showcase.

For access, collaboration, enhancements, custom implementations, or technical discussion, please contact me directly.

GitHub: @Zsaqr
