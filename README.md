# Craigslist Scraper
[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=craigslist-scraper&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=craigslist-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=craigslist-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=craigslist-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

[![Discord](https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge)](https://discord.com/invite/Pds3gBmKMH)

[<u>Craigslist
Scraper</u>](https://oxylabs.io/products/scraper-api/web/craigslist?utm_source=github&utm_medium=referral&utm_content=craigslist-scraper&groupid=877) is
a scraping tool that overcomes advanced anti-bot systems and helps you
gather public data from Craigslist on any scale you need. This guide
will show you how to scrape Craigslist using Oxylabs’ [<u>Scraper
API</u>](https://oxylabs.io/products/scraper-api?utm_source=github&utm_medium=referral&utm_content=craigslist-scraper&groupid=877).

- [What is the Craigslist Scraper?](#what-is-the-craigslist-scraper)
- [How it works](#how-it-works)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What is the Craigslist Scraper?

Craigslist listings are plain pages, but they are regional, short-lived and quick to challenge
repeated automated requests — so the difficulty is in collecting them steadily, not in parsing them.
The Craigslist Scraper is Oxylabs' Web API pointed at those pages: send the listing or search URL
and get the page back, with proxy selection and retries handled server-side.

Listings disappear, so a collection run is a snapshot. Scheduling matters more here than on a
catalogue that changes slowly.

> **About this guide:** Web Scraper API is currently available to existing customers only — the documentation now lists it as *Web Scraper API (Classic)*. It is kept for customers who already use Web Scraper API. If you are new to Oxylabs, use [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=craigslist-scraper&groupid=877) and the [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=craigslist-scraper&groupid=877) instead.

## How it works

You can get Craigslist data by sending a request to our API with the
URLs you want to access and scrape. The API will return the HTML of any
public Craigslist page.

### Python code example

The below code sample sends a request to our service, which uses a
headless browser to execute JavaScript and sends back the HTML of a
Craigslist page:

```python
import requests
from pprint import pprint

# Structure payload.
payload = {
   'source': 'universal',
   'url': 'https://berlin.craigslist.org/search/ela#search=1~gallery~0~0',
   'geo_location': 'Germany',
   'render': 'html'
}

# Get a response.
response = requests.request(
    'POST',
    'https://realtime.oxylabs.io/v1/queries',
    auth=('USERNAME', 'PASSWORD'), #Your credentials go here
    json=payload
)

# Instead of response with job status and results URL, this will return the
# JSON response with results.
pprint(response.json())
```

Visit the
[<u>documentation</u>](https://developers.oxylabs.io/products/web-scraper-api?utm_source=github&utm_medium=referral&utm_content=craigslist-scraper&groupid=877)
to find more payload parameters and other details.

### Output sample

```json
{
  "results": [
    {
      "content": "<!doctype html>\n<html lang=\"en\">\n<head>
      ...
      </script></body>\n</html>\n",
      "created_at": "2023-09-21 14:26:52",
      "updated_at": "2023-09-21 14:27:10",
      "page": 1,
      "url": "https://berlin.craigslist.org/search/ela#search=1~gallery~0~0",
      "job_id": "7110630468831163393",
      "status_code": 200
    }
  ]
}
```

Oxylabs Craigslist Scraper API will ease your scraping processes
significantly. Use it to gather public data, such as jobs, items,
services, and ads. If you have any questions, feel free to get in touch
with us via [<u>live chat</u>](https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=craigslist-scraper&groupid=877) or
[<u>email</u>](mailto:support@oxylabs.io).

Also, check this tutorial on [pypi](https://pypi.org/project/craiglist-scraper-api/)

## Practical use cases

| Use case | What you collect |
| --- | --- |
| Classified-ad monitoring | New listings matching a search, by city |
| Price research | Asking prices for a category over time |
| Local market analysis | Supply and pricing differences between regions |
| Vehicle and property data | Structured fields from listing pages |
| Lead sourcing | Posts matching a saved query, collected on a schedule |
| Archival snapshots | Listings captured before they expire |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **One of the largest proxy pools on the market:** 175M+ residential IPs across 195 countries, with country, city, state, ZIP, ASN and coordinate-level targeting.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=craigslist-scraper&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Why do my requests stop working?

Repeated automated requests from one address get challenged. Routing them through the API is what keeps a scheduled job running.

### Can I scrape more than one city?

Yes — each region is its own subdomain, so loop over the regions you need.

### Does it return parsed fields?

The example returns HTML. Parse it yourself, or use the API's parsing where the target supports it.

### How often should I collect?

Often enough that listings do not expire between runs — for most categories, daily.

### Is scraping Craigslist legal?

Public listings are generally collectable, but the site's terms apply and listings can contain personal data. Collect only what you need.

## Learn more

- [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=craigslist-scraper&groupid=877)
- [All e-commerce targets](https://oxylabs.io/products/web-api/scrape/targets/craigslist?utm_source=github&utm_medium=referral&utm_content=craigslist-scraper&groupid=877)
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=craigslist-scraper&groupid=877)
- [Integrations and code examples](https://oxylabs.io/resources/integrations?utm_source=github&utm_medium=referral&utm_content=craigslist-scraper&groupid=877)
- [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=craigslist-scraper&groupid=877)

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=craigslist-scraper&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
