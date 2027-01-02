# How to find businesses without a website on Google Maps

Search Google Maps for one trade in one city and keep only the listings with an empty website field.
The free [Google Maps Scraper Kit](../README.md) does that with one flag, `--no-website`:

```bash
python3 scripts/scrape.py "barber shops in Tulsa OK" --city "Tulsa, OK" --depth 20 --no-website --has-phone
```

Measured on 2027-01-02: this command searched 100 barber shops in Tulsa and kept **32 that have a phone
number and no website**, in 41 seconds. They land in `results-<code>.csv` in the kit folder, which opens
in Excel or Google Sheets. Setup is [below](#do-it-step-by-step) and takes three commands.

## Do it step by step

You need [Python 3.9 or newer](https://www.python.org/downloads), [git](https://git-scm.com) and Google
Chrome. There is no API key and no account. On Windows, type `py` in place of `python3`.
Open a terminal (macOS: Terminal; Windows: PowerShell).

1. Get the kit and start its engine:

   ```bash
   git clone https://github.com/Mahanaicoach/google-maps-scraper-kit.git
   cd google-maps-scraper-kit
   python3 scripts/engine.py start
   ```

2. Run the search for your trade and city:

   ```bash
   python3 scripts/scrape.py "barber shops in Tulsa OK" --city "Tulsa, OK" --depth 20 --no-website --has-phone
   ```

3. Want only businesses that clearly have customers? Add `--min-reviews 10` to the same command. Put all
   your filters in one run, because each run searches Google again.

4. Next week, ask only for new ones. Replace `results-old.csv` with the name of the file you already have.
   If nothing is new, the new file has only its header row:

   ```bash
   python3 scripts/scrape.py "barber shops in Tulsa OK" --city "Tulsa, OK" --depth 20 --no-website --has-phone --exclude results-old.csv
   ```

## Which trades to try

The share without a website changes a lot by trade. Each row is one search in Tulsa, Oklahoma, on
2027-01-02, with `--depth 20`. Google does not return the same number every time, so the barber shop row
differs a little from the run at the top of this page:

| Trade | No website | Of those, with a phone | With a phone and 10 or more reviews |
|---|---|---|---|
| Auto repair shops | 35 of 80 (44%) | 27 | 20 |
| Barber shops | 45 of 120 (38%) | 37 | 33 |
| Handymen | 45 of 120 (38%) | 42 | 9 |
| Nail salons | 37 of 120 (31%) | 34 | 31 |
| House cleaning | 16 of 120 (13%) | 15 | 1 |
| Landscapers | 6 of 120 (5%) | 6 | 3 |

In Denver on the same day, 5 of 120 dentists (4%) had none. This is one city on one day, not a national
figure. Run the same search in your own city before you choose a trade: leave out `--no-website` and count
the empty cells in the `website` column.

## Check each one before you contact it

- **The field can be out of date.** The business may have a site it never added to its listing. Search its
  name before you call.
- **A social page counts as a website.** Some listings give a Facebook or Instagram page as their
  website, so `--no-website` leaves them out: 8 of 120 nail salons and 5 of 120 barber shops in the searches above. To
  find those too, run without `--no-website` and look for `facebook.com` or `instagram.com` in the
  `website` column.
- **You get phone numbers, not emails.** The kit finds emails on business websites, and these businesses
  have none.

## What to expect

- Google Maps stops a search at about 120 results. For a whole city, add `--grid 3`:
  [how to get more than 120 results](google-maps-more-than-120-results.md).
- The same search can return fewer places on a second run. On 2027-01-02 one search gave 120 places, and the
  same search right after it gave 20. If a result looks far too small, run it again.
- Google can slow you down after many searches from one connection. Run one search at a time.
- Scraping Google Maps is against Google's Terms of Service, and phone numbers are personal data. Check
  the calling rules where you and the business are, and read [Responsible use](../README.md#responsible-use).

## Related

- [How to get more than 120 results from Google Maps](google-maps-more-than-120-results.md)
- [Roofing contractor leads](recipes/roofing-contractor-leads.md)
- [Every flag of the Python command](google-maps-scraper-python.md)
- [Kit README](../README.md)
