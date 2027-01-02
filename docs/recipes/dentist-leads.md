# Scrape dentist leads from Google Maps for free

Search Google Maps for dentists in one city and save them as a CSV with phone, email, website, address and
rating. The free [Google Maps Scraper Kit](../../README.md) runs on your own computer with no API key.
Measured on 2026-11-01 with the command in step 1: 100 dentists in Denver, 98 with a phone and 42 with an
email, in 44 seconds.

## Step 1: Run one search

You need [Python 3.9 or newer](https://www.python.org/downloads), [git](https://git-scm.com) and Google
Chrome. Open a terminal (macOS: Terminal; Windows: PowerShell), get the kit, start its engine, then test with
one search at the default depth:

```bash
git clone https://github.com/Mahanaicoach/google-maps-scraper-kit.git
cd google-maps-scraper-kit
python3 scripts/engine.py start
python3 scripts/scrape.py "dentists in Denver CO" --city "Denver, CO" --depth 5
```

On Windows, type `py` in place of `python3`. With Docker, `docker compose up -d` starts the same engine
instead of the `engine.py` line.

Open the CSV and read the "emails found" line in the terminal. If the rows look right, widen the run.

## Step 2: Cover the whole city

One search stops at about 120 listings. Split the city into a 3 x 3 grid of map tiles:

```bash
python3 scripts/scrape.py "dentists in Denver CO" --city "Denver, CO" --grid 3
```

That is 9 jobs, run one at a time. Results are deduped on `place_id`, and rows far outside the city are dropped.

## Step 3: Social profiles (on by default)

Social profiles are on by default. The CSV has `instagram`, `facebook`, `linkedin`, `tiktok`, `youtube` and `x` columns, filled from links on each practice website. Add `--no-socials` if you do not want them:

```bash
python3 scripts/scrape.py "dentists in Denver CO" --city "Denver, CO" --grid 3 --no-socials
```

Want specialists too? The kit ships a ready batch file with dentists, orthodontists, dental hygienists and pediatric dentists in Denver:

```bash
python3 scripts/scrape.py --keywords-file examples/queries.example.txt --city "Denver, CO"
```

## Example output

Illustrative rows only:

| title | phone | emails | website | review_rating | instagram |
|---|---|---|---|---|---|
| Example Dental Studio | +1 303-555-0101 | hello@example.com | example.com | 4.9 | instagram.com/exampledental |
| Sample Family Dentistry | +1 303-555-0102 | front@example.org | example.org | 4.6 | |
| Demo Orthodontics | +1 303-555-0103 |  | example.net | 4.8 | instagram.com/demoortho |

## Columns that matter for dental outreach

- `title` and `phone`: who to call, and the number to call.
- `emails`: the published practice inbox. The email crawl reads the homepage, then contact and about pages.
- `website`: the site you will review before you reach out.
- `category`: separates general dentists from orthodontists and other specialists.
- `review_rating`: a quick read on the practice's reputation. `review_count` works [headless](../../SETUP.md#review-counts-hours-and-reviews) and supports `--min-reviews` filtering.
- `instagram`, `facebook`, `linkedin` (and `tiktok`, `youtube`, `x`): on by default, filled when the site links them. `--no-socials` drops them.

## What to expect

- Emails appear only when a practice publishes one on its website. Expect some empty cells.
- A grid is slower than one search and more likely to trip rate limits. Run one job at a time.
- Add proxies for large or repeated runs. Heavy use without them can get your IP temporarily rate-limited.
- Socials appear only when the practice links them on its own site.
- Phones and emails are personal data, so read [Responsible use](../../README.md#responsible-use) before outreach.

## Related

- [Roofing contractor leads recipe](roofing-contractor-leads.md)
- [Google Maps email scraper](../google-maps-email-scraper.md)
- [Kit README](../../README.md)
