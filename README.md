[Dubai Real Estate Scraper Propertyfinder Bayut Dubizzle](https://apify.com/redoubtable_bubble/dubai-real-estate-scraper-propertyfinder-bayut-dubizzle?fpr=data)

# 🏙️ Dubai Property Pro: Real Estate Listing Scraper

**High-performance property listing scraper for PropertyFinder, Bayut, and Dubizzle. Built for modern JavaScript-heavy websites.**

![Actor Quality](https://img.shields.io/badge/Quality-Stable-brightgreen)
![Build Status](https://img.shields.io/badge/Build-Passing-brightgreen)
![Runtime](https://img.shields.io/badge/Runtime-Playwright-blue)

---

## 🎯 What does Dubai Property Pro do?

**Dubai Property Pro** is a specialized web scraping Actor designed to extract structured data from **individual property listing pages** on the UAE’s leading real estate portals: **PropertyFinder**, **Bayut**, and **Dubizzle**.

The Actor uses a **headless browser (Playwright)** to accurately render and extract data from JavaScript-driven pages that cannot be reliably scraped with simple HTTP requests.

---

## 🚀 Key Features

- **JavaScript-Aware Scraping:** Accurately extracts data from dynamic property listing pages.
- **Multi-Portal Support:** Works with Bayut, Dubizzle, and PropertyFinder listing URLs.
- **Structured Output:** Returns clean, well-structured property data suitable for analysis and automation.
- **Dataset + Output Support:** Results are stored in both the Apify Dataset and Actor Output.
- **QA-Optimized Execution:** Configured to run reliably within Apify Store limits.

---

## 💼 Business Use Cases

- **Market Research:** Analyze property prices and listings across Dubai communities.
- **Lead Enrichment:** Collect structured property data for CRM and outreach workflows.
- **Portfolio Monitoring:** Track specific listings over time.
- **Data Pipelines:** Export data to CSV, Excel, JSON, or APIs for downstream processing.

---

## 🛠️ How to Use

1. **Provide Listing URLs:** Paste one or more property detail page URLs from supported portals.
2. **Adjust Limits (Optional):** Configure concurrency or request limits if needed.
3. **Run & Export:** Start the Actor and export results from the Dataset or Output tab.

---

## 📥 Input Example

```
{
  "startUrls": [
    { "url": "https://www.bayut.com/property/details-8345210.html" }
  ],
  "maxConcurrency": 1,
  "maxRequestsPerRun": 1
}
```