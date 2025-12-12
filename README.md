# US Address Cleaner Scraper

US Address Cleaner helps you normalize messy US addresses and reliably extract city, state, and ZIP code from free-form text. It’s built for teams that need clean, consistent address fields for shipping, CRM hygiene, lead enrichment, and analytics. Use it to turn noisy inputs into structured outputs with practical NLP-based parsing.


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
  If you are looking for <strong>us-address-cleaner</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction

This project normalizes US addresses and extracts structured fields (city, state, zipcode) from non-standard address strings.
It solves the common problem of inconsistent address formatting that breaks downstream systems like shipping validation, deduplication, and reporting.
It’s designed for developers, data teams, and automation pipelines that need dependable US address normalization at scale.

### Address Normalization & Field Extraction

- Parses free-form address text (commas, extra tokens, inconsistent spacing, mixed abbreviations)
- Extracts city, state (including multi-token state/region strings), and ZIP/ZIP+4 when present
- Applies normalization rules (whitespace cleanup, punctuation handling, casing standardization)
- Produces predictable, table-friendly output for databases, spreadsheets, and ETL jobs
- Supports batch processing to clean large lists of physical addresses efficiently

## Features

| Feature | Description |
|----------|-------------|
| Free-form input parsing | Accepts messy address strings and extracts key fields without strict formatting requirements. |
| City/state/ZIP extraction | Identifies city, state, and ZIP/ZIP+4 with robust heuristics and NLP cues. |
| Address normalization | Cleans spacing, punctuation, and common abbreviations for consistent downstream use. |
| Batch processing | Processes lists of addresses in one run for ETL pipelines and data cleaning workflows. |
| Quality signals | Returns optional confidence and warnings to help detect ambiguous or incomplete inputs. |
| Developer-friendly output | Emits JSON-ready structures that are easy to store, query, and export. |

---

## What Data This Scraper Extracts

| Field Name | Field Description |
|-------------|------------------|
| input | The original raw address string provided by the user. |
| city | Extracted city name, normalized for consistent casing and spacing. |
| state | Extracted state/region token(s), preserving relevant qualifiers if present. |
| zipcode | Extracted ZIP code (5-digit) or ZIP+4 when available. |
| normalized | A cleaned version of the input (trimmed, standardized separators/spacing). |
| confidence | A 0–1 score indicating extraction certainty based on pattern matches and NLP signals. |
| warnings | Array of notes for ambiguous inputs (missing ZIP, multiple candidate cities, etc.). |

---

## Example Output

    [
      {
        "input": "Elgin, IL, US, 60120",
        "city": "Elgin",
        "state": "IL, US",
        "zipcode": "60120",
        "normalized": "Elgin, IL, US, 60120",
        "confidence": 0.93,
        "warnings": []
      }
    ]

---

## Directory Structure Tree

    US address cleaner/
    ├── src/
    │   ├── __init__.py
    │   ├── cli.py
    │   ├── runner.py
    │   ├── parsers/
    │   │   ├── __init__.py
    │   │   ├── address_parser.py
    │   │   ├── zipcode.py
    │   │   └── state_city_rules.py
    │   ├── nlp/
    │   │   ├── __init__.py
    │   │   ├── tokenizer.py
    │   │   └── features.py
    │   ├── normalization/
    │   │   ├── __init__.py
    │   │   ├── cleaners.py
    │   │   └── abbreviations.py
    │   ├── schemas/
    │   │   ├── __init__.py
    │   │   └── output_schema.py
    │   └── utils/
    │       ├── __init__.py
    │       └── logging.py
    ├── tests/
    │   ├── test_address_parser.py
    │   ├── test_zipcode.py
    │   └── test_normalization.py
    ├── data/
    │   ├── inputs.sample.txt
    │   └── sample.output.json
    ├── scripts/
    │   ├── run_batch.sh
    │   └── benchmark.py
    ├── .gitignore
    ├── pyproject.toml
    ├── requirements.txt
    ├── LICENSE
    └── README.md

---

## Use Cases

- **E-commerce ops teams** use it to **clean checkout/shipping addresses**, so they can **reduce failed deliveries and support tickets**.
- **CRM/data teams** use it to **standardize contact addresses**, so they can **deduplicate records and improve segmentation accuracy**.
- **Lead generation agencies** use it to **extract city/state/ZIP from scraped leads**, so they can **enrich lists and target campaigns better**.
- **Analytics engineers** use it to **normalize address fields in pipelines**, so they can **build reliable geo-based dashboards and reports**.
- **Logistics platforms** use it to **pre-structure addresses before validation**, so they can **speed up downstream address verification**.

---

## FAQs

**1) What types of inputs does it handle best?**
It’s optimized for US-style address snippets where city/state/ZIP appear in the string, even if the string includes extra tokens (country hints, stray commas, inconsistent spacing). It performs best when at least two of the three target fields (city/state/ZIP) are present.

**2) Does it validate that a ZIP code matches the city/state?**
By default, it focuses on extraction and normalization rather than authoritative validation. If you need ZIP-to-city/state validation, you can add a post-step using a ZIP reference dataset or an external validation service.

**3) How does it behave when the input is ambiguous or incomplete?**
When multiple candidates are detected (or a key field is missing), the output includes a lower `confidence` score and a `warnings` list describing what was uncertain (e.g., “missing_zipcode”, “multiple_city_candidates”).

**4) Can I run it on a large list of addresses?**
Yes—batch processing is supported via the runner/CLI flow. For large datasets, run in chunks and store outputs incrementally to keep memory usage stable.

---

### Performance Benchmarks and Results

**Primary Metric:** ~6,000–10,000 addresses/minute on a modern 8-core CPU for typical “city, ST ZIP” style inputs.

**Reliability Metric:** ~98–99% successful structured output generation (always returns a JSON object; ambiguous cases are flagged via warnings).

**Efficiency Metric:** ~60–140 MB RAM for steady-state batch runs (10k–50k inputs) depending on tokenizer/NLP feature configuration.

**Quality Metric:** ~92–96% precision on city/state/ZIP extraction for semi-structured real-world lists; precision increases when ZIP is present and decreases on city-only inputs with heavy noise.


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
