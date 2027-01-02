# Scrape restaurant leads from Google Maps for free

Search Google Maps for restaurants, cafes and pizza places in one city and save them as a CSV with phone,
email, website, address and rating. The free [Google Maps Scraper Kit](../../README.md) runs on your own
computer with no API key. Measured on 2026-11-01: a 3 x 3 grid of Manhattan gave 471 different restaurants
in 5 minutes 21 seconds, without reading their websites for emails, against 119 for one plain search ([commands](../../README.md#measured-not-estimated)).

## Step 1: Run one search

You need [Python 3.9 or newer](https://www.python.org/downloads), [git](https://git-scm.com) and Google
Chrome. Open a terminal (macOS: Terminal; Windows: PowerShell), get the kit, start its engine, then test with
one search at the default depth:

```bash
git clone https://github.com/Mahanaicoach/google-maps-scraper-kit.git
cd google-maps-scraper-kit
python3 scripts/engine.py start
python3 scripts/scrape.py "restaurants in Austin TX" --city "Austin, TX" --depth 5
```

On Windows, type `py` in place of `python3`. With Docker, `docker compose up -d` starts the same engine
instead of the `engine.py` line.

Open the CSV and read the "emails found" line in the terminal before you scale up.

## Step 2: Cover the food categories you sell to

Food businesses sit in many Google Maps categories. A search for restaurants may miss cafes and pizza places. Add each term with `--keyword` to run them as one job and one CSV:

```bash
python3 scripts/scrape.py "restaurants in Austin TX" --keyword "cafes in Austin TX" --keyword "pizza in Austin TX" --city "Austin, TX"
```

For a whole city past the ~120 per search cap, add `--grid 3`. It splits the city into 9 map tiles, runs them one at a time and dedupes on `place_id`.

## Step 3: Add opening hours and booking links

Google's search results carry no price range at the moment, so `price_range` comes back empty. Qualify with `status` (open or closed now), `open_hours` and `reservations` (table-booking links) instead. `--full` keeps all raw columns, including these three. Weekly opening hours work [headless](../../SETUP.md#review-counts-hours-and-reviews) when Google supplies them:

```bash
python3 scripts/scrape.py "restaurants in Austin TX" --city "Austin, TX" --full
```

To keep the file lean, pick your own columns with `--fields` (the six social columns still follow unless you add `--no-socials`):

```bash
python3 scripts/scrape.py "restaurants in Austin TX" --city "Austin, TX" --fields "title,phone,emails,website,category,status,open_hours,reservations,review_rating"
```

## Example output

Illustrative rows only:

| title | phone | emails | category | status | reservations | review_rating |
|---|---|---|---|---|---|---|
| Example Kitchen | +1 512-555-0101 | hello@example.com | Restaurant | Open · Closes 10 PM | example.com/book | 4.6 |
| Sample Slice | +1 512-555-0102 | orders@example.org | Pizza restaurant | Open · Closes 11 PM |  | 4.4 |
| Demo Coffee House | +1 512-555-0103 |  | Cafe | Closed · Opens 7 AM |  | 4.7 |

## Columns that matter for restaurant outreach

- `category`: splits restaurants, cafes and pizza places so you can tailor each message.
- `status`: whether the venue is open right now, so you can time a call. Needs `--full` or `--fields`.
- `open_hours`: the week's opening hours, when Google supplies them. Needs `--full` or `--fields`.
- `reservations`: table-booking links. A listing with one takes bookings online. Needs `--full` or `--fields`.
- `review_rating`: a signal of reputation. `review_count` works [headless](../../SETUP.md#review-counts-hours-and-reviews) and supports `--min-reviews` filtering.
- `phone`, `emails` and `website`: the contact channels.

## What to expect

- Emails appear only when a business publishes one on its website. Many venues will have an empty cell.
- `price_range` and `menu` stay empty: Google's search results carry no price range or menu link at the moment. Not every listing has `reservations` either.
- A grid or many keywords is a large job. Run one job at a time and add proxies for repeated runs.
- Heavy use without proxies can get your IP temporarily rate-limited by Google for minutes to hours.
- Phones and emails are personal data, so read [Responsible use](../../README.md#responsible-use) before outreach.

## Related

- [Roofing contractor leads recipe](roofing-contractor-leads.md)
- [Google Maps scraper in Python](../google-maps-scraper-python.md)
- [Kit README](../../README.md)
