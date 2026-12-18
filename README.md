# Google Play Scraper: Reviews & App Details ($0.10/1k)

This Google Play scraper returns user reviews, app details and search results for any package name or Play Store URL, in the language and country you choose. One dataset holds `app` rows (score, rating histogram, install range, price, in-app purchase range, developer contacts, version) and `review` rows (star score, text, helpful votes, app version, date, and the developer reply with its date when one exists). No Google account, no API key and no proxies are needed.

It is built for product teams who read reviews after each release, researchers who compare apps across markets, and analysts who export review text for sentiment work. Reviews are fetched in batches of up to 200, up to 100,000 per app, newest first, by relevance or by rating, with an optional single-star filter.

**Where it runs:** [https://apify.com/graphphd/google-play-scraper](https://apify.com/graphphd/google-play-scraper) on the Apify platform. **Price:** $0.10 per 1,000 rows; the same on every Apify plan, and the free plan's monthly credit is enough for a first run. You pay for rows saved to the dataset, nothing else.

**Availability (December 2026):** the Store page opens in mid-January 2027, because Apify lets a new account publish five Actors per month and the first five went ahead of this one. Until then the Actor runs by invitation: [open an issue](https://github.com/graph-lgtm/google-play-scraper/issues/new) with the email of your Apify account and I will share the Actor with you. The examples below work unchanged once you have access.

This repository holds ready-to-run examples for calling the Actor from Python, Node.js, curl and a schedule, plus example inputs and a redacted sample of the output. The Actor's own documentation (every field, FAQ, limits) is on the Store page.

## Quick start

1. Create a free Apify account and copy the API token from **Settings → API & Integrations**.
2. Put the token in the `APIFY_TOKEN` environment variable.
3. Run one of the examples. Each one reads [`input.example.json`](input.example.json), starts the Actor, waits for it to finish and prints the first rows.

**Python**

```bash
pip install apify-client
python examples/run.py
```

**Node.js**

```bash
cd examples && npm install
node run.mjs
```

**curl** (one call that runs the Actor and returns the dataset as CSV):

```bash
bash examples/run.sh
```

No code: open the [Store page](https://apify.com/graphphd/google-play-scraper), paste the same input into the form and press **Start**. The results appear under **Storage → Dataset**, downloadable as JSON, CSV or Excel.

## Example input

```json
{
  "appIds": [
    "com.spotify.music"
  ],
  "includeDetails": true,
  "includeReviews": true,
  "maxReviewsPerApp": 100,
  "reviewsSort": "newest",
  "maxResults": 200
}
```

### Input fields

| Field | Type | Default | What it does |
|---|---|---|---|
| `appIds` | list | prefilled: `["com.spotify.music"]` | Package names (com.spotify.music) or Play Store URLs. |
| `searchQueries` | list |  | Search terms; each is run separately. |
| `maxAppsPerQuery` | integer | `30` | How many apps to keep from each search query (Google Play returns at most 30). |
| `language` | string | `"en"` | Two-letter language code for app texts and reviews, e.g. en. |
| `country` | string | `"us"` | Two-letter country code for the Play Store, e.g. us, gb, de. |
| `includeDetails` | boolean | `true` | Save a details row for each item. |
| `includeReviews` | boolean | `true` | Also save user reviews for each app. |
| `maxReviewsPerApp` | integer | `100` | How many of the most recent reviews to save per app. |
| `reviewsSort` | choice | `"newest"` | Reviews sort: Newest, Most relevant, Rating. |
| `scoreFilter` | integer | `0` | 0 = all. For several ratings at once use the list below. |
| `scores` | list |  | Keep only reviews with these ratings, e.g. 1 and 2 for complaints; filtered on Google's side, one pass per rating. |
| `reviewsSince` | string |  | Keep only reviews written on or after this date (YYYY-MM-DD). |
| `reviewKeywords` | list |  | Keep only reviews whose text contains one of these words or phrases (case-insensitive), e.g. crash, ads, refund. |
| `reviewAppVersions` | list |  | Keep only reviews written for app versions containing one of these, e.g. 9.2 or 9.2.1. |
| `onlyNew` | boolean | `false` | Remember the reviews you already received and save only the ones not seen before; app details rows are always saved. |
| `stateName` | string |  | Optional. Separate onlyNew memories for different schedules or filter sets, e.g. complaints. |
| `maxResults` | integer | `1000` | You pay per app or review row saved. |

`proxyConfiguration` (Apify Proxy settings) is also accepted; the Store page says when it helps.

## Only new rows on every run

Switch on `onlyNew` and give the watch a `stateName`. The Actor remembers what it already delivered under that name and the next run saves only rows it has not seen before, so a daily schedule produces a clean stream of new rows without duplicates. Skipped rows are not charged. The second example input does exactly that:

```json
{
  "appIds": [
    "com.spotify.music"
  ],
  "includeDetails": true,
  "includeReviews": true,
  "maxReviewsPerApp": 100,
  "reviewsSort": "newest",
  "maxResults": 200,
  "reviewsSince": "2026-12-01",
  "onlyNew": true,
  "stateName": "spotify-reviews"
}
```

To start over, run with a new `stateName`.

## Output

One row per result. Fields in the sample: `appId`, `appTitle`, `appVersion`, `country`, `createdAt`, `language`, `repliedAt`, `replyText`, `reviewId`, `score`, `scrapedAt`, `text`, `thumbsUpCount`, `type`, `url`, `userImage`, `userName`.

[`output.sample.json`](output.sample.json) holds a few real rows from a recent run, with personal fields blanked and long texts shortened.

## Run it on a schedule

In Apify Console open the Actor, choose **Schedules**, pick the interval and save the input. Add a webhook or an integration (Slack, email, Google Sheets, Make, Zapier, n8n) under **Integrations** to get the new rows where you work. The [Apify integrations docs](https://docs.apify.com/platform/integrations) list the options.

## Notes

- Source: public Google Play pages. Use the data in line with the source's terms and the law that applies to you.
- Questions and problems: open an issue in this repository or use the **Issues** tab on the Store page.
- More Actors by the same author: [github.com/graph-lgtm](https://github.com/graph-lgtm) and [apify.com/graphphd](https://apify.com/graphphd).

## License

The examples in this repository are MIT licensed. The Actor itself runs on Apify and is not part of this repository.
