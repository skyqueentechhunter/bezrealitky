# Bezrealitky Scraper

Bezrealitky Scraper is a focused data extraction tool designed to collect structured real estate listings from the Bezrealitky platform. It helps users analyze property offers across regions, transaction types, and estate categories with clean, consistent outputs suitable for analytics and reporting.

The project delivers reliable access to housing market data, making it easier to compare listings, track trends, and build downstream applications using real-world property information.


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
  If you are looking for <strong>bezrealitky</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction

This project collects and structures real estate listings based on user-defined geographic and property filters. It solves the problem of manually browsing and comparing hundreds of listings by providing normalized data in a machine-friendly format.

It is built for analysts, developers, investors, and businesses that need accurate and filterable property data for decision-making.

### Regional Real Estate Data Collection

- Supports multiple countries and administrative regions
- Filters by transaction intent such as sale or rent
- Handles different estate categories like flats and houses
- Produces consistent, structured records ready for analysis
- Designed for repeatable and scalable data collection workflows

## Features

| Feature | Description |
|----------|-------------|
| Region-Based Filtering | Collect listings from specific countries, provinces, or states. |
| Transaction Type Control | Narrow results by sale or rental offers for precise targeting. |
| Estate Category Selection | Focus on flats, houses, or multiple property types at once. |
| Structured Output | Delivers clean, predictable fields for easy integration. |
| Scalable Queries | Designed to handle multiple regions and filters efficiently. |

---

## What Data This Scraper Extracts

| Field Name | Field Description |
|-------------|------------------|
| listingId | Unique identifier for the property listing. |
| title | Short headline describing the property. |
| price | Listed price of the property. |
| currency | Currency associated with the price. |
| transactionType | Indicates sale or rental listing. |
| estateType | Property category such as flat or house. |
| region | Geographic region or province of the property. |
| locality | City or local area name. |
| size | Property size, typically in square meters. |
| rooms | Number of rooms in the property. |
| url | Direct link to the listing detail page. |

---

## Example Output

    [
      {
        "listingId": "BR-948271",
        "title": "Modern 2-room apartment",
        "price": 5200000,
        "currency": "CZK",
        "transactionType": "PRODEJ",
        "estateType": "BYT",
        "region": "praha",
        "locality": "Prague 7",
        "size": 54,
        "rooms": 2,
        "url": "https://www.bezrealitky.cz/nemovitosti/948271"
      }
    ]

---

## Directory Structure Tree

    Bezrealitky/
    ├── src/
    │   ├── main.py
    │   ├── client/
    │   │   ├── request_handler.py
    │   │   └── response_parser.py
    │   ├── filters/
    │   │   ├── regions.py
    │   │   ├── transaction_types.py
    │   │   └── estate_types.py
    │   ├── models/
    │   │   └── listing.py
    │   └── utils/
    │       └── validators.py
    ├── data/
    │   ├── sample_input.json
    │   └── sample_output.json
    ├── config/
    │   └── settings.example.json
    ├── requirements.txt
    └── README.md

---

## Use Cases

- **Real estate analysts** use it to compare regional price trends, so they can identify high-growth areas.
- **Property investors** use it to monitor sale listings, so they can spot undervalued opportunities.
- **Rental platforms** use it to aggregate rental data, so they can benchmark market rates.
- **Developers** use it to feed property data into dashboards, so they can build housing market tools.
- **Researchers** use it to study housing availability, so they can produce data-backed insights.

---

## FAQs

**What regions are supported by this project?**
The project supports multiple countries and their administrative regions, allowing users to target specific provinces or states depending on their data needs.

**Can I filter results by both transaction and estate type?**
Yes, transaction intent (sale or rent) and estate categories (such as flats or houses) can be combined for highly specific queries.

**Is the output suitable for analytics tools?**
The data is structured and normalized, making it easy to import into spreadsheets, databases, or visualization platforms.

**How flexible is the input configuration?**
Inputs are fully configurable through structured files, allowing quick adjustments without code changes.

---

### Performance Benchmarks and Results

**Primary Metric:** Processes hundreds of listings per region in a single execution cycle.

**Reliability Metric:** Consistently returns complete records with stable field coverage across regions.

**Efficiency Metric:** Optimized request handling minimizes redundant data processing and resource usage.

**Quality Metric:** High data completeness with validated fields for pricing, location, and property attributes.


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
