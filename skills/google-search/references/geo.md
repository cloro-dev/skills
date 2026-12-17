# Location, device, language and depth

Source: <https://cloro.com/docs/api-reference/endpoint/monitor-google>.

## City or region

```json
{
  "query": "emergency plumber",
  "country": "US",
  "location": "New York,New York,United States"
}
```

`location` takes any Google canonical location name: a city, a state or a region (`"California,United States"`). Google lists about 100,000 locations at <https://developers.google.com/google-ads/api/reference/data/geotargets>.

If you have your own UULE strings, send `uule` instead of `location`. Do not send both.

## Device

```json
{ "query": "running shoes", "country": "GB", "device": "ios" }
```

| Value | SERP |
|---|---|
| `desktop` | Desktop (default) |
| `ios` | Mobile, Safari on iPhone |
| `android`, `mobile` | Mobile, Chrome on Android |

## Language

`hl` sets the interface language and can differ from the country. Example: a Portuguese-language SERP in the US is `"country": "US", "hl": "pt-BR"`.

## Depth

```json
{ "query": "project management software", "country": "US", "pages": 3 }
```

`pages` takes 1 to 3 on every device. Google asks for sign-in on page 4 and later, so a request past result 30 returns `400`. Organic results, People Also Ask and related searches from all pages come back in one response. Each item has a `page` field.

For results past page 3, send a phone `device` with `infiniteScroll`. `pages` can then go up to 10, for up to 100 organic results:

```json
{ "query": "project management software", "country": "US", "device": "mobile", "pages": 6, "infiniteScroll": true }
```

The response is one page, as the phone shows it after the loads: every result has `page` 1, and `position` counts from 1 to the last result. It costs the same as the same number of `pages`. `device` must be `mobile`, `ios` or `android`. `desktop` returns `400`.

To drive pagination yourself, send a `url` with `start`. `start` plus `num` can be at most 30. `start=10` with `num=20` returns ranks 11 to 30. `start=20` with no `num` returns ranks 21 to 30.

## Search by URL

```json
{ "url": "https://www.google.com/search?q=canon+ij+scanner+software&hl=en&gl=us&num=30" }
```

cloro reads `q` (required), `gl`, `hl`, `uule`, `num` and `start` from the URL. `num=30` becomes 3 pages and costs the same as `pages: 3`. With `infiniteScroll`, `num` sets the depth (`num=100` is 10 pages), and a `start` above 0 returns `400`. Do not send `location`, `uule`, `pages`, `gl` or `hl` with a value that differs from the URL: the request fails with `400`. `device` and `include` stay at the top level.

## Country coverage

`GET /v1/countries?model=google` lists the countries for Google Search. The AI Overview has its own list: `model=aioverview`.
