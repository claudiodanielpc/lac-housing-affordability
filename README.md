# lac-housing-affordability — Online housing listings for Latin America and the Caribbean

This repository holds the code used to collect and clean the online housing listings behind the housing affordability analysis for Latin America and the Caribbean. The final dataset has **293,012 for-sale and for-rent listings** (222,822 for sale, 70,190 for rent) from 15 countries. They were collected from six real estate platforms between 25 May and 26 June 2026.

**The listing data are not included in this repository.** The section [Platform terms of use and data redistribution](#platform-terms-of-use-and-data-redistribution) explains why.

---

## Repository structure

```
lac-housing-affordability/
├── README.md
├── requirements.txt
├── exchange_rates_imf_lac.csv       # IMF exchange rates used in step 4 (subset)
├── .gitignore
├── .gitattributes
├── scraping/
│   ├── 01_scraping_cities.ipynb     # Properati, Yapo, Encuentra24, Pincali, InfoCasas
│   ├── 02_scraping_wimoveis.ipynb   # Wimoveis (Brazil)
│   ├── 03_join_bronze.ipynb         # Combines all raw files into one bronze file
│   └── 04_clean_listings.ipynb      # Cleaning, USD conversion, outlier filters → 293,012 listings
├── distances/                       # R scripts: network distances and travel times to employment subcenters (r5r)
└── indexes/
    ├── indexes_and_transactions_lac.ipynb   # Downloads official and institutional housing price indexes
    ├── housing_indexes.csv                  # SHF (Mexico), Banco Central de Chile, Banco de la República (Colombia), FipeZap (Brazil)
    └── transactions_riodejaneiro.csv        # ITBI property transactions, Prefeitura do Rio de Janeiro
```

The `scraping/` folder contains the full pipeline that produces the 293,012 listings. `distances/` and `indexes/` are separate parts of the project and do not feed into the listings dataset.

---

## Pipeline

All notebooks in `scraping/` are run from that folder. Paths are relative to it.

| Step | Notebook | Input | Output |
|---|---|---|---|
| 1 | `01_scraping_cities.ipynb` | Platform websites | `scraping_output_cities/raw/*_raw.csv` (one file per task), `bronze_cities_*.csv` |
| 2 | `02_scraping_wimoveis.ipynb` | Wimoveis | `scraping_output_wimoveis_v3/raw/bronze_wimoveis_*.csv` |
| 3 | `03_join_bronze.ipynb` | `scraping_output_cities/raw/` | `scraping_output_cities/final/bronze_cities_full_20260531.csv` (475,569 rows) |
| 4 | `04_clean_listings.ipynb` | Bronze file and IMF exchange rates | `scraping_output/final/clean_scrap_cities.csv` (293,012 rows) |

### Step 1 — Scraping by city (`01_scraping_cities.ipynb`)

There is one scraper function per platform. Each task covers one combination of platform, city, transaction type (sale or rent) and, where the site requires it, property type (house or apartment). Tasks run three at a time in a thread pool.

- Requests use `requests` and `BeautifulSoup`. Fields come from the visible listing cards and from the JSON-LD data embedded in the page, when the site provides it.
- Each request waits a random 2–6 seconds (depending on the platform), rotates the browser user agent, and retries up to three times with exponential backoff.
- Each task keeps paging until a page comes back empty or until the page limit (`max_pages`) is reached.
- Each task's result is saved as its own raw CSV. Rows collected, run time and errors are written to `scraping_output_cities/logs/scraping_log.csv`.
- Every scraper returns the same set of columns (see [Output schema](#output-schema)).

The notebook runs the main task list first, then InfoCasas, then Pincali (one task per Mexican municipality). It also has a QuintoAndar (Brazil) scraper. Its listings are collected but dropped in step 4, because Wimoveis is the source used for Brazil.

### Step 2 — Wimoveis (`02_scraping_wimoveis.ipynb`)

Wimoveis blocks most automated access and only serves Brazilian IP addresses. This step:

- needs a VPN connection located in Brazil;
- uses `curl_cffi` to reproduce a Chrome browser's TLS fingerprint;
- reads listings from the site's internal search API (`rplis-api/postings`) instead of the HTML pages;
- deduplicates by posting ID and stops paging when a page brings no new IDs;
- runs one task at a time, because the session is shared.

It covers 21 cities × sale and rent × houses and apartments. Maceió runs in a separate cell. The last cell joins all the raw files into `bronze_wimoveis_<timestamp>.csv` (197,712 rows).

> **Manual step:** copy the `bronze_wimoveis_<timestamp>.csv` file from `scraping_output_wimoveis_v3/raw/` into `scraping_output_cities/raw/` before running step 3.

### Step 3 — Join (`03_join_bronze.ipynb`)

1. Joins the individual Pincali raw files into `bronze_pincali_full.csv`.
2. Joins every `bronze*.csv` file in `scraping_output_cities/raw/`, removes Mexican listings that have no price, and saves `bronze_cities_full_20260531.csv`.

Before running it, make sure `scraping_output_cities/raw/` has only the bronze files you mean to combine. A `bronze_pincali_<timestamp>.csv` left over from step 1 would duplicate the Pincali listings.

### Step 4 — Cleaning (`04_clean_listings.ipynb`)

| Stage | Rule | Rows after |
|---|---|---|
| Raw bronze | — | 475,569 |
| Base cleaning | Drop Guatemala and Nicaragua (insufficient coverage) and the iCasas and QuintoAndar sources. Infer property type from the title when it is missing; keep houses and apartments only. Pull the currency out of the price text. Parse price and size whatever the thousands and decimal separators. Drop listings with no price or size. Remove duplicates by normalized title, price and country. Group Mexican municipalities into metropolitan zones. | 358,939 |
| USD conversion | Merge IMF period-average rates (*US Dollar per domestic currency*). Use the latest monthly value, falling back to quarterly and then annual. Listings already in USD, and all listings in Uruguay, Paraguay and Bolivia, are taken as USD. Chilean listings in Unidades de Fomento are converted at 1 UF = 39,841.72 CLP. | — |
| Absolute limits | Size between 15 and 600 m²; price ≥ USD 50; price per m² ≥ 0.5 and ≤ 300 (rent) or ≤ 15,000 (sale) | 330,379 |
| Percentile trimming | Within each country × property type × transaction type, keep values between the 2nd and 98th percentiles. Applied in turn to price, size and price per m². | **293,012** |

Text fields are normalized with Python's `re` module before deduplication, so non-breaking spaces (`\xa0`, `\u202f`) in titles are handled the same way whether or not pandas uses pyarrow-backed strings.

**Exchange-rate file.** Step 4 reads `exchange_rates_imf_lac.csv` from the repository root. It is a subset of the IMF *Exchange Rates* dataset (bulk download from the IMF data portal, released 23 April 2026): series *US Dollar per domestic currency*, *Period average*, for the 17 countries scraped. All original columns are kept.

---

## Coverage

| Platform | Country | Scraping locations | Sale | Rent |
|---|---|---|---:|---:|
| Properati | Argentina | 7 | 5,136 | 3,114 |
| Properati | Colombia | 6 | 5,583 | 3,254 |
| Properati | Ecuador | 2 | 2,177 | 1,250 |
| Properati | Peru | 1 | 986 | 347 |
| Yapo | Chile | 1 (Santiago Metropolitan Region) | 1,706 | 816 |
| Pincali | Mexico | 8 metropolitan zones (124 municipalities scraped) | 77,490 | 14,586 |
| Encuentra24 | Costa Rica | 1 | 1,140 | 506 |
| Encuentra24 | Dominican Republic | 1 | 1,334 | 281 |
| Encuentra24 | El Salvador | 1 | 484 | 95 |
| Encuentra24 | Honduras | 1 | 188 | 30 |
| Encuentra24 | Panama | 1 | 3,073 | 1,803 |
| InfoCasas | Bolivia | 2 | 3,002 | 1,767 |
| InfoCasas | Paraguay | 1 | 2,702 | 2,480 |
| InfoCasas | Uruguay | 1 | 3,265 | 2,240 |
| Wimoveis | Brazil | 21 | 114,556 | 37,621 |
| **Total** | **15 countries** | | **222,822** | **70,190** |

In Mexico, each municipality was scraped on its own and then assigned to its metropolitan zone: CDMX, Guadalajara, Monterrey, Querétaro, Puebla-Tlaxcala, Tijuana, Toluca or León.

---

## Output schema

`clean_scrap_cities.csv`:

| Column | Description |
|---|---|
| `city` | City, region or municipality as scraped |
| `name` | Listing title (lowercase, whitespace normalized) |
| `price` | Price in the listing's currency |
| `currency` | Currency taken from the price text (blank = local currency) |
| `type` | `Apartment` or `House` |
| `size` | Size in m² |
| `bedrooms`, `bathrooms` | As reported in the listing |
| `latitude`, `longitude` | Coordinates, when the platform provides them |
| `street`, `locality` | Address fields from the listing |
| `region` | State or province; metropolitan zone for Mexico |
| `consultation_date` | Date and time the listing was collected |
| `source` | Platform |
| `country` | Country |
| `operation` | `sell` or `rent` |
| `rate`, `last_update` | IMF exchange rate (USD per unit of local currency) and its period |
| `price_usd` | Price in US dollars |
| `price_per_sq_meter` | `price_usd / size` |

---

## Requirements

```
pip install -r requirements.txt
```

- Python 3.10 or later.
- A VPN located in Brazil, for step 2.

Listings change daily. Running steps 1 and 2 again will give a different dataset. The 293,012 count can be reproduced only from the original bronze file.

---

## Platform terms of use and data redistribution

The listings were collected for research purposes only: estimating housing prices, rents and affordability indicators. **Neither the raw nor the cleaned data are redistributed.**

The terms of use of every platform in this project limit the copying, reproduction or redistribution of their content, and most of them also prohibit automated extraction. The listings also contain content supplied by advertisers, such as titles, addresses and coordinates, which belongs to them or to the platform. The repository therefore contains only code. No listing-level data are included. The notebooks keep only summary outputs (task logs, row counts and tables by country), with no individual listings.

| Platform | Operator | Relevant provisions | Terms |
|---|---|---|---|
| Properati | Lifull Connect | Users may not reproduce, compile, copy, extract, distribute, transmit, sell or resell site content. Listing content belongs to the advertisers. | [Legal notice](https://www.lifullconnect.com/legal-notice-properati-esp/) |
| Yapo | Yapo.cl SpA | Site material may not be copied, reproduced, republished or distributed. Personal downloads are allowed, but not in quantities that form a database. Robots, spiders and scrapers are prohibited without prior written authorization. | [Términos y condiciones](https://yapo.cl/terminos-condiciones) |
| Pincali | Pincali | Pincali keeps all intellectual property. Users may not copy, distribute or reproduce content, run compilation or scraping processes, or make commercial use of the content without written consent. | [Terms of Service](https://www.pincali.com/en/terms) |
| Encuentra24 | Encuentra24.com AG | Bots, spiders or any automated system to extract data (scraping) are prohibited. Each country has its own version of the terms. | [Terms (Panama)](https://www.encuentra24.com/terms-pa) |
| InfoCasas | InfoCasas | Content belongs to InfoCasas or its licensors. Automated systems to extract listings, images or contact data are prohibited without prior written authorization, as is building databases with other users' information. | [Términos (Uruguay)](https://www.infocasas.com.uy/faq) |
| Wimoveis | Grupo QuintoAndar | Materials may not be used, copied, reproduced or distributed without prior written consent. Spiders, robots, crawlers and data-capture tools are prohibited. | [Termos de uso](https://www.wimoveis.com.br/terminos.bum) |

This table summarizes the terms as published in December 2026 and is not a legal opinion. Terms change over time and differ by country, so check the current version on each site.

Anyone who runs this code is responsible for complying with each platform's terms of use and with the data protection laws that apply.

---

## Methodology reference

For a fuller description of source selection, scraping architecture and cleaning, see the data collection section of *Priced Out: The Housing Affordability Crisis in Latin America and the Caribbean*.
