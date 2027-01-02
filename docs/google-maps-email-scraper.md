# How to scrape emails from Google Maps for free

Google Maps listings have no email field. To get emails, you collect the listings first and then read
each business's own website. The [Google Maps Scraper Kit](../README.md) is a free Google Maps email scraper that does both in one command,
on your own computer, with no API key (setup is [below](#run-it)):

```bash
python3 scripts/scrape.py "dentists in Denver CO" --city "Denver, CO" --depth 5
```

Measured on 2026-11-01: 100 dentists, 98 phone numbers and **42 with an email address**, in 44 seconds.
The result is a CSV file with the email next to the phone, website and address. A business that shows no
email on its website gets an empty cell.

## How emails are found

Emails are on by default. Once the Maps search is done, the script reads each business website, 16 sites at a time:

1. It fetches the homepage and reads any email there.
2. If the homepage shows none, it fetches up to 3 contact and about pages on the same site.

The engine's own email option is left off: it reads homepages only, so this crawl, which also reads contact and about pages, finds more.

The crawl reads `mailto:` links and plain text on those pages. It drops junk such as image file names, placeholder addresses and website-builder domains. It sorts addresses on the business's own domain first and keeps at most 3 per row. It runs in plain Python code, so it costs zero AI tokens.

When the crawl ends, the script prints one found-rate line: how many businesses got an email, and their share of all rows.

## Run it

You need [Python 3.9 or newer](https://www.python.org/downloads), [git](https://git-scm.com) and Google Chrome. Open a terminal
(macOS: Terminal; Windows: PowerShell), get the kit, start its engine once, then run a search:

```bash
git clone https://github.com/Mahanaicoach/google-maps-scraper-kit.git
cd google-maps-scraper-kit
python3 scripts/engine.py start
python3 scripts/scrape.py "dentists in Denver CO" --city "Denver, CO" --depth 5
```

With Docker, `docker compose up -d` starts the same engine instead of the `engine.py` line. On Windows, use `py` in place of `python3`.

Check homepages only for a quicker run, or skip emails entirely for the fastest run:

```bash
python3 scripts/scrape.py "dentists in Denver CO" --city "Denver, CO" --no-deep-emails
python3 scripts/scrape.py "dentists in Denver CO" --city "Denver, CO" --no-email
```

The CSV lands in `results-<short job id>.csv` unless you pass `--out`.

## Example output

Illustrative rows only:

| title | phone | emails | website | category |
|---|---|---|---|---|
| Example Dental Studio | +1 303-555-0101 | hello@example.com | example.com | Dentist |
| Sample Family Dentistry | +1 303-555-0102 | front@example.org, info@example.org | example.org | Dentist |
| Demo Smile Center | +1 303-555-0103 |  | example.net | Dentist |

The empty `emails` cell on the last row is normal. That site published no email the kit could read.

## What to expect

- Expect emails on a fraction of rows, not all of them. A business with no website, or a site with no visible email, returns an empty cell.
- Instagram bios are not read. The default CSV has Instagram, Facebook, LinkedIn, TikTok, YouTube and X profile links from each website instead. Add `--no-socials` to skip them.
- Add `--verify-emails` to drop addresses whose domain does not exist and to see who hosts each domain's mail (`email_host`: Google Workspace, Microsoft 365, other). Add `--has-email` to keep only rows with an address.
- Email extraction visits every website, so a run with emails is slower than one with `--no-email`.
- Google Maps returns about 120 listings per search. Add `--grid 3` to split the city into 9 map tiles and get past that cap, with duplicates removed ([measured](google-maps-more-than-120-results.md)).
- Heavy use without proxies can get your IP temporarily rate-limited by Google for minutes to hours. Run one job at a time and add proxies for large or repeated runs.
- Scraping Google Maps is against Google's Terms of Service and emails are personal data, so read [Responsible use](../README.md#responsible-use) before you send anything.

## Related

- [Scrape Google Maps leads with Claude Code](scrape-google-maps-leads-with-claude-code.md)
- [Google Maps scraper in Python](google-maps-scraper-python.md)
- [Kit README](../README.md)
