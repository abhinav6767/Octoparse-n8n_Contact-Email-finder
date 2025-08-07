# 🔍 Website Contact Info Extractor – n8n + Octoparse Automation

A complete automation workflow that extracts contact information (emails, mailto links, and contact forms) from websites listed in a Google Sheet.

It includes:
- ✅ A **no-code n8n workflow** for website crawling, email extraction, and data appending
- ✅ An **Octoparse flow** to scrape **Google Maps** and extract **website links**
- 📬 Optional email notification when processing completes

---

## ⚙️ Features

### n8n Workflow
- Load website URLs from a Google Sheet
- Scrape internal links from each website
- Extract contact emails, `mailto:` links, and contact form URLs
- Filter duplicates and append to the same or another Google Sheet
- Sends completion alert via email

### Octoparse Flow
- Scrapes Google Maps search results
- Extracts website links of local businesses
- Outputs URLs in a clean structured format (CSV or JSON)
