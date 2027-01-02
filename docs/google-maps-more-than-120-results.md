# How to get more than 120 results from Google Maps

Google Maps stops a search at about 120 results, however far you scroll. To get more, split the city
into smaller map areas, run the same search in each one, and remove the duplicates. The free
[Google Maps Scraper Kit](../README.md) does that with one flag:

```bash
python3 scripts/scrape.py "dentists in Denver CO" --city "Denver, CO" --grid 2 --depth 20
```

Measured on 2027-01-02 from one home connection: the plain search stopped at **120** dentists. The same
search with `--grid 2` returned **248**, with duplicates removed, in 1 min 55 s.

## Why Google Maps stops at 120

The limit belongs to Google, not to your tool. The result list loads about 20 places at a time and ends
at roughly 120. Scrolling longer, or raising `--depth`, does not pass it. The maintainers of another
scraper [describe the same limit](https://github.com/omkarcloud/google-maps-scraper/discussions/132).

The official API is stricter: Text Search in the Places API
[returns at most 60 results](https://developers.google.com/maps/documentation/places/web-service/text-search)
for one search.

## Three ways past the limit

| Method | How | Good for |
|---|---|---|
| Narrower searches by hand | Search "dentists in Capitol Hill Denver", then the next area, then merge the files | One small city, once |
| Grid | `--grid 3` cuts the city into 3 x 3 map tiles and searches each one | Most cities |
| Grid that splits full tiles | `--deep-scan` starts with the grid, then cuts every tile that is still full into 4 | Dense trades in big cities, such as restaurants |

## Do it step by step

You need Python 3.9 or newer and Google Chrome. On Windows, type `py` in place of `python3`.

1. Get the kit and start its engine:

   ```bash
   git clone https://github.com/Mahanaicoach/google-maps-scraper-kit.git
   cd google-maps-scraper-kit
   python3 scripts/engine.py start
   ```

2. Run one plain search. If it returns well under 100 places, Google has shown you everything and you
   do not need a grid:

   ```bash
   python3 scripts/scrape.py "dentists in Denver CO" --city "Denver, CO" --depth 20 --no-email --no-socials
   ```

3. If it stops near 120, run the grid. Leave out the last two flags when you want emails and social
   profiles too; the run then also visits each business website:

   ```bash
   python3 scripts/scrape.py "dentists in Denver CO" --city "Denver, CO" --grid 3 --depth 20 --no-email --no-socials
   ```

4. If tiles still come back full, let the kit split them:

   ```bash
   python3 scripts/scrape.py "restaurants in Denver CO" --city "Denver, CO" --deep-scan --depth 20 --no-email --no-socials
   ```

The result is one CSV file. Each place appears once, matched on Google's own place ID, and places
outside the city's rectangle on the map are dropped.

## Measured results

| Search | Plain search | With a grid |
|---|---|---|
| Dentists in Denver (2027-01-02) | 120 places, 31 s | `--grid 2 --depth 20`: 248 places, 1 min 55 s |
| Restaurants in Manhattan (2026-11-01) | 119 places, 34 s | `--grid 3 --depth 6`: 471 places, 5 min 21 s |

One run each, without proxies. Your numbers depend on the city and the day.

## What to expect

- **A grid takes longer.** Tiles run one at a time, so `--grid 3` is nine searches.
- **Bigger is not always better.** `--grid` goes up to 10, which is 100 searches. Start with 2 or 3.
- **Google can slow you down.** Many searches from one connection can get it limited for minutes to
  hours. Add `--proxy` for large or repeated runs.
- **No tool can promise every business.** Google decides what each search shows.
- Scraping Google Maps is against Google's Terms of Service, and phone numbers and emails are personal
  data. Read [Responsible use](../README.md#responsible-use) first.

## Related

- [Google Maps email scraper](google-maps-email-scraper.md)
- [Every flag of the Python command](google-maps-scraper-python.md)
- [Kit README](../README.md)
