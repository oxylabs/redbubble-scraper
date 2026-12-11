# Redbubble Scraper API

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=redbubble-scraper&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=redbubble-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=redbubble-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=redbubble-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

Oxylabs’ [Redbubble Scraper](https://oxylabs.io/products/web-api/scrape/ecommerce/redbubble?utm_source=github&utm_medium=referral&utm_content=redbubble-scraper&groupid=877) is a dedicated endpoint for collecting public Redbubble data, so you do not have to build and maintain the fetching layer yourself. New projects reach it through [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=redbubble-scraper&groupid=877); this guide explains how the Redbubble Scraper works and provides code examples you can run.

- [What is the Redbubble Scraper?](#what-is-the-redbubble-scraper)
- [How it works](#how-it-works)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What is the Redbubble Scraper?

Redbubble is a print-on-demand marketplace, which makes its catalogue shaped differently from a
retailer's. One design by one independent artist is sold across dozens of product types —
stickers, shirts, prints, cases — each with its own price, sizes and colours. The design is the
thing that repeats; the product is the variant.

So the question "what does this cost?" has no single answer: price depends on the product type,
the size and any promotion running at the time, and promotions on Redbubble are frequent and
site-wide. Listings are artist-uploaded, so metadata quality varies and tags matter more than
structured categories. Pages render client-side, so ask for a rendered result.

> **About this guide:** Web Scraper API is currently available to existing customers only — the documentation now lists it as *Web Scraper API (Classic)*. It is kept for customers who already use Web Scraper API. If you are new to Oxylabs, use [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=redbubble-scraper&groupid=877) and the [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=redbubble-scraper&groupid=877) instead.

## How it works

You can get Redbubble results by providing your own URLs to our service. We can return the HTML, parsed JSON, or Markdown output for any page you like.

### Python code example

The example below illustrates how you can get HTML of Redbubble page.

```python
import requests
from pprint import pprint

# Structure payload.
payload = {
    'source': 'universal',
    'url': 'https://www.redbubble.com/g/t-shirts'
}

# Get response.
response = requests.request(
    'POST',
    'https://realtime.oxylabs.io/v1/queries',
    auth=('user', 'pass1'),
    json=payload,
)

# Instead of response with job status and results url, this will return the
# JSON response with the result.
pprint(response.json())
```
Find code examples for other programming languages [**here**](https://github.com/oxylabs/redbubble-scraper/tree/main/code%20examples)

### Output Example
```json
{
  "results": [
    {
      "content": "<!DOCTYPE html><html lang=\"en\"><head><title data-react-helmet=\"true\">T-Shirts for Sale | Redbubble</ ... </html>",
      "created_at": "2025-02-20 12:32:00",
      "updated_at": "2025-02-20 12:32:06",
      "page": 1,
      "url": "https://www.redbubble.com/g/t-shirts",
      "job_id": "7165684517376645121",
      "status_code": 200
    }
  ]
}
```
With our Redbubble Scraper, you can seamlessly extract public data from any of your targeted Redbubble web pages. Gather the necessary artwork details, such as artist name, medium, price, and reviews. Use these insights to understand market trends and maintain a competitive edge. If you need any assistance, our support team is readily available through live chat or you can email us at support@oxylabs.io.

## Practical use cases

| Use case | What you collect |
| --- | --- |
| Design and trend research | Which themes, tags and styles surface for a search term over time |
| Price and promotion monitoring | How a design's price varies across product types and through site-wide sales |
| Artist and catalogue analysis | An artist's listings, showing range, pricing and product coverage |
| Marketplace benchmarking | How the same theme is priced and presented against other print-on-demand sites |
| Product-type coverage | Which items a design is offered on, since one artwork is sold across many products |
| Ranking research | Where a listing places for a search term, and how that moves with season and promotion |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=redbubble-scraper&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Why does one design have many prices?

A single design is sold on many product types, each priced separately, with further variation by size and colour. Collect the product variant alongside the price or the number will not mean anything.

### Can I collect artist information?

Yes. Listings are attributed to the artist's public shop, and the shop page lists their other designs. Treat artist names as the public handles they are.

### How do I handle promotions?

Redbubble runs frequent site-wide discounts, so a scraped price is a point-in-time figure. Record the timestamp and, where shown, the original price next to the discounted one.

### Does it render JavaScript?

Yes. Search results and product variants load client-side, so request a rendered page. The example below handles this through the Universal source.

### Is scraping Redbubble legal?

Collecting publicly available information is generally permitted, but it depends on your jurisdiction, the data and your use of it. Note that designs themselves are the artists' copyrighted work — collecting listing data is not a licence to reuse the artwork. Take your own legal advice.

## Learn more

- [Redbubble Scraper API](https://oxylabs.io/products/web-api/scrape/ecommerce/redbubble?utm_source=github&utm_medium=referral&utm_content=redbubble-scraper&groupid=877) — the product page for this target
- [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=redbubble-scraper&groupid=877) — parameters, sources and response formats
- [E-commerce scraping targets](https://oxylabs.io/products/web-api/scrape/ecommerce?utm_source=github&utm_medium=referral&utm_content=redbubble-scraper&groupid=877) — other marketplaces and retailers
- [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=redbubble-scraper&groupid=877) — usage, credentials and live chat

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=redbubble-scraper&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
