<p align="center">
  <a href="https://scrapfly.io/scrapers/google-flights"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Google Flights Scraper for Python. Flight results and price insights." width="100%">
  </picture></a>
</p>

# Google Flights Scraper for Python

Call `scrape_flights` to compare itineraries. Use `scrape_price_insights` separately to see how fares for the route compare with typical prices.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-google-flights) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/google-flights-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [google_flights.py](google_flights.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_flights` | `origin`, `destination`, `depart` | `ret`, `currency` |
| `scrape_price_insights` | `origin`, `destination`, `depart` | `ret`, `currency` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_flights '{"origin": "ORIGIN", "destination": "DESTINATION", "depart": "DEPART"}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_flights`

The parser returns the price as text. A flight with no quoted fare has a null price.

```json
{
  "type": "object",
  "properties": {
    "search_date": {"type": "string"},
    "route": {"type": "string"},
    "departure_date": {"type": "string"},
    "return_date": {"type": ["string", "null"]},
    "flights": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "airline": {"type": ["string", "null"]},
          "flight_number": {"type": ["string", "null"]},
          "departure_time": {"type": ["string", "null"]},
          "departure_airport": {"type": ["string", "null"]},
          "arrival_time": {"type": ["string", "null"]},
          "arrival_airport": {"type": ["string", "null"]},
          "duration": {"type": ["string", "null"]},
          "stops": {"type": "integer"},
          "layovers": {
            "type": "array",
            "items": {
              "type": "object",
              "properties": {
                "airport": {"type": "string"},
                "duration": {"type": ["string", "null"]}
              }
            }
          },
          "price": {"type": ["string", "null"]},
          "currency": {"type": "string"},
          "cabin_class": {"type": ["string", "null"]},
          "plane_model": {"type": ["string", "null"]},
          "extensions": {"type": "array", "items": {"type": "string"}},
          "legroom": {"type": ["string", "null"]}
        }
      }
    }
  }
}
```

<details>
<summary><code>scrape_price_insights</code> · best_booking_window, current_price_level, typical_range_low, typical_range_high</summary>

```json
{
  "type": ["object", "null"],
  "properties": {
    "best_booking_window": {"type": ["string", "null"]},
    "current_price_level": {"type": ["string", "null"]},
    "typical_range_low": {"type": ["integer", "null"]},
    "typical_range_high": {"type": ["integer", "null"]},
    "savings_vs_typical": {"type": ["string", "null"]},
    "calendar_grid": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "depart": {"type": "string"},
          "ret": {"type": "string"},
          "price": {"type": "integer"}
        }
      }
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/google-flights-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
