# Scrape roofing leads from Google Maps for free

Search Google Maps for roofing contractors in one city and save them as a CSV with phone, email, website,
address and rating. The free [Google Maps Scraper Kit](../../README.md) runs on your own computer with no
API key. Measured on 2026-11-01: one Phoenix search, filtered to a rating of 4 or more and a phone number,
gave 59 roofers, 38 with an email, in 29 seconds ([command](../../README.md#measured-not-estimated)).

## Step 1: Run one search

You need [Python 3.9 or newer](https://www.python.org/downloads), [git](https://git-scm.com) and Google
Chrome. Open a terminal (macOS: Terminal; Windows: PowerShell), get the kit, start its engine, then test with
one search at the default depth:

```bash
git clone https://github.com/Mahanaicoach/google-maps-scraper-kit.git
cd google-maps-scraper-kit
python3 scripts/engine.py start
python3 scripts/scrape.py "roofing contractors in Phoenix AZ" --city "Phoenix, AZ" --depth 5
```

On Windows, type `py` in place of `python3`. With Docker, `docker compose up -d` starts the same engine
instead of the `engine.py` line.

Check the preview and the email found-rate line before you scale up.

## Step 2: Batch the roofing variants

Roofers list themselves under different names on Google Maps. Put each variant on its own line in a keywords file. Blank lines and lines starting with `#` are ignored.

`roofing.txt`:

```text
# One keyword per line. All lines run as one job and one CSV.
roofing contractor in Phoenix AZ
roof repair in Phoenix AZ
roofers in Phoenix AZ
```

Run them as one job:

```bash
python3 scripts/scrape.py --keywords-file roofing.txt --city "Phoenix, AZ"
```

## Step 3: Cover the whole city

Each search stops at about 120 listings. Add `--grid 3` to split the city into 9 map tiles, run one at a time, with duplicates removed on `place_id`:

```bash
python3 scripts/scrape.py --keywords-file roofing.txt --city "Phoenix, AZ" --grid 3
```

Each of these commands also returns Instagram, Facebook, LinkedIn, TikTok, YouTube and X links found on each website. Add `--no-socials` to skip them.

## Example output

Illustrative rows only:

| title | phone | emails | website | category | review_rating |
|---|---|---|---|---|---|
| Example Roofing Co | +1 602-555-0101 | estimates@example.com | example.com | Roofing contractor | 4.9 |
| Sample Roof Repair | +1 602-555-0102 | info@example.org | example.org | Roofing contractor | 4.5 |
| Demo Roofers | +1 602-555-0103 |  | example.net | Roofer | 4.3 |

## Columns that matter for roofing outreach

- `phone`: the main contact channel for most trade businesses.
- `emails`: filled when the roofer publishes one. The email crawl reads the homepage, then contact and about pages.
- `website`: an empty cell here also means no email or socials could be found.
- `category`: shows how each business describes itself.
- `review_rating`: a quick read on reputation. `review_count` works [headless](../../SETUP.md#review-counts-hours-and-reviews) and supports `--min-reviews` filtering.

## What to expect

- Overlapping terms find the same business more than once. The engine lists each place once per job, and the script dedupes on `place_id` as well, so the CSV has no repeats.
- Emails appear only when a business publishes one on its website.
- A grid with three keywords is a large job. The script prints a rate-limit warning and proceeds.
- Add proxies for large or repeated runs. Heavy use without them can get your IP temporarily rate-limited.
- Phones and emails are personal data, so read [Responsible use](../../README.md#responsible-use) before outreach.

## Related

- [Dentist leads recipe](dentist-leads.md)
- [Restaurant leads recipe](restaurant-leads.md)
- [Kit README](../../README.md)
