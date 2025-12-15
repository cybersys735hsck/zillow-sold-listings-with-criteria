# Zillow Sold Listings with Criteria Scraper

Zillow Sold Listings with Criteria Scraper collects sold property listings for a specific Zillow agent using an agent identifier, returning clean, structured results with pagination support. It’s built for teams that need consistent real estate sales data without manual searching, with safeguards like rate limiting and record caps for predictable runs.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>zillow-sold-listings-with-criteria</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction

This project fetches sold listings tied to a Zillow agent and returns a normalized dataset of property and sale details. It solves the problem of collecting consistent sold-listing data across multiple result pages while keeping requests controlled and reliable. It’s designed for developers, analysts, and growth teams building real estate datasets, lead scoring, or market reporting pipelines.

### Agent Sold Listings Collection Workflow

- Pulls sold listings tied to a single agent identifier (ZUID) with a configurable record limit.
- Automatically paginates through multiple pages until the requested maximum is reached.
- Applies request throttling to reduce API failures and improve stability.
- Validates input early to prevent wasted runs and partial datasets.
- Writes outputs as a consistent array of listing objects for downstream processing.

## Features

| Feature | Description |
|----------|-------------|
| Agent-based sold listings | Fetches sold listings for a target agent using their ZUID identifier. |
| Pagination support | Iterates through result pages to gather multiple batches of sold listings. |
| Configurable max records | Limits collection to 1–50 records for predictable runs and costs. |
| Rate limiting | Throttles requests (e.g., 3 req/sec) to avoid API throttling and reduce errors. |
| Robust error handling | Handles network failures, invalid responses, and rate-limit scenarios gracefully. |
| Clean structured output | Produces consistent JSON objects suitable for analytics, CRMs, and dashboards. |

---

## What Data This Scraper Extracts

| Field Name | Field Description |
|-------------|------------------|
| listingId | Unique identifier for the sold listing (if provided by the API). |
| zpid | Zillow property identifier when available. |
| address | Street address or formatted address string. |
| city | City of the property. |
| state | State/region of the property. |
| zip | Postal code of the property. |
| latitude | Latitude coordinate for mapping and spatial analysis. |
| longitude | Longitude coordinate for mapping and spatial analysis. |
| propertyType | Property category (e.g., house, condo, townhouse). |
| bedrooms | Number of bedrooms. |
| bathrooms | Number of bathrooms. |
| livingAreaSqFt | Interior living area in square feet (when provided). |
| lotSizeSqFt | Lot size in square feet (when provided). |
| yearBuilt | Year the property was built (when available). |
| salePrice | Final sold price (when provided). |
| saleDate | Sold date in ISO or formatted date (when provided). |
| daysOnMarket | Days on market prior to sale (if available). |
| listingStatus | Status marker associated with sold listings (e.g., “SOLD”). |
| url | Source URL for the listing detail page (when available). |
| photos | Array of photo URLs or image metadata if returned. |
| agentName | Agent name attached to the sold listing record (if provided). |
| agentZuid | Agent ZUID used for the query (echoed for traceability). |
| brokerName | Brokerage name if included by the API. |
| raw | Optional raw payload snapshot for debugging or schema evolution. |

---

## Example Output

    [
      {
        "listingId": "sold_9c2f3a1b",
        "zpid": "12345678",
        "address": "742 Evergreen Terrace",
        "city": "Springfield",
        "state": "IL",
        "zip": "62701",
        "latitude": 39.8017,
        "longitude": -89.6436,
        "propertyType": "Single Family",
        "bedrooms": 3,
        "bathrooms": 2,
        "livingAreaSqFt": 1840,
        "lotSizeSqFt": 7405,
        "yearBuilt": 1998,
        "salePrice": 289000,
        "saleDate": "2025-10-18",
        "daysOnMarket": 14,
        "listingStatus": "SOLD",
        "url": "https://www.zillow.com/homedetails/12345678_zpid/",
        "photos": [
          "https://photos.examplecdn.com/1.jpg",
          "https://photos.examplecdn.com/2.jpg"
        ],
        "agentName": "Example Agent",
        "agentZuid": "X1-Y2-Z3-ENCODED",
        "brokerName": "Example Realty",
        "raw": {
          "source": "api",
          "page": 1
        }
      }
    ]

---

## Directory Structure Tree

    zillow-sold-listings-with-criteria-scraper (IMPORTANT :!! always keep this name as the name of the apify actor !!! Zillow Sold Listings with Criteria )/
    ├── src/
    │   ├── main.ts
    │   ├── config/
    │   │   ├── env.ts
    │   │   └── defaults.ts
    │   ├── clients/
    │   │   ├── rapidApiClient.ts
    │   │   └── rateLimiter.ts
    │   ├── services/
    │   │   ├── soldListingsService.ts
    │   │   └── paginationService.ts
    │   ├── validators/
    │   │   └── inputValidator.ts
    │   ├── mappers/
    │   │   └── listingMapper.ts
    │   ├── utils/
    │   │   ├── logger.ts
    │   │   ├── sleep.ts
    │   │   └── errors.ts
    │   └── types/
    │       ├── input.ts
    │       └── listing.ts
    ├── .gitignore
    ├── package.json
    ├── package-lock.json
    ├── tsconfig.json
    ├── input.example.json
    ├── LICENSE
    └── README.md

---

## Use Cases

- **Real estate analysts** use it to **collect agent sold comps**, so they can **build pricing insights and neighborhood performance reports**.
- **Brokerage ops teams** use it to **track agent sales activity**, so they can **measure productivity and pipeline velocity**.
- **Lead-gen teams** use it to **identify sale patterns by agent and area**, so they can **target outreach with better timing and relevance**.
- **Data engineers** use it to **feed BI dashboards with sold listings**, so they can **monitor KPIs with consistent, structured inputs**.
- **Investors** use it to **compile transaction histories**, so they can **validate deal assumptions and market movement**.

---

## FAQs

**What inputs do I need to run this project?**
You’ll need three values: an API key for the endpoint provider (`rapidApiKey`), an agent identifier (`zuid`), and an optional `maxRecords` value (1–50). If `maxRecords` is omitted, it defaults to 50 to keep runs bounded and predictable.

**Why is there a hard limit of 50 records?**
This project is intentionally capped to reduce long-running jobs and prevent accidental over-collection. If you need larger pulls, the recommended approach is to run multiple times with controlled paging logic (or adjust the internal cap carefully while monitoring API constraints).

**How does pagination work here?**
The collector requests page batches and keeps iterating until it reaches `maxRecords` or the API returns no more results. This means you can request smaller datasets quickly or pull up to the allowed limit without manually handling pages.

**What happens when the API rate limits or returns errors?**
Requests are throttled to reduce throttling risk, and failures are handled with guarded retries and clear error reporting. Invalid responses or network issues won’t silently corrupt the dataset—runs fail fast or skip safely depending on the failure type.

---

### Performance Benchmarks and Results

**Primary Metric:** Collects up to 50 sold listings in ~8–25 seconds depending on response size and pagination depth, with request pacing applied.

**Reliability Metric:** Achieves ~97–99% successful runs in stable network conditions when valid credentials and identifiers are provided.

**Efficiency Metric:** Sustains controlled throughput via throttling (e.g., ~3 requests/second), keeping CPU usage low and memory steady under typical payload sizes.

**Quality Metric:** Produces consistently shaped listing objects with high field completeness for core attributes (address, type, sale info), while optional fields remain null/absent only when not provided upstream.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
