# WeatherNow

A responsive, serverless live weather application that displays current conditions, 24-hour outlooks, 5-day forecasts, weather highlights, and 48-hour severe-weather alerts for any city, town, or location worldwide.

Built with **HTML5**, **CSS / Tailwind CSS v4**, and **vanilla JavaScript** on the frontend, backed by a **Python AWS Lambda** function proxying the **OpenWeatherMap** APIs through **Amazon API Gateway** and **Amazon CloudFront**.

---

## Features

- **Worldwide Place Search & Geolocation:** Search any city, town, or `Place, Country` query (e.g., `Durgapur, IN`, `Austin, US`) with automatic OpenWeatherMap Geocoding fallback for smaller localities, or click **Use my location** to fetch weather by browser coordinates (`lat`/`lon`).
- **Live Weather Dashboard:** Displays current temperature, "feels like", today's high/low, condition-aware sky gradients and day/night icons, local observation time, humidity, wind speed & compass direction, visibility, barometric pressure, and sunrise/sunset arc.
- **24-Hour & 5-Day Forecasts:**
  - **Hourly outlook:** Next 24 hours in the location's local time (interpolated hourly from 3-hour OpenWeatherMap forecast slots), scrollable via touch, mouse drag, arrow buttons, or keyboard arrows.
  - **5-day forecast:** Daily condition, rain probability, and min/max temperature range bars scaled across the 5-day span.
- **48-Hour Severe-Weather Alerts:** Analyzes the next 48 hours of forecast data for heavy rain, thunderstorms, and strong wind gusts, surfacing a status pill (`No alert`, `Watch`, or `Warning`) and expandable alert details.
- **Unit Toggle & Recent Searches:** Switch between **°C** and **°F** anytime; your selected unit, last viewed location, and up to 5 recent searches are saved in `localStorage`.
- **Zero Frontend Runtime Dependencies:** Compiled Tailwind utilities and the embedded font live directly in `style.css`, with inline SVG icons in `index.html` and no external CDN scripts.

---

## Architecture

```text
Browser
  │
  ├── Static assets (/, /index.html, /style.css, /script.js, /config.js, ...)
  │     └── Amazon CloudFront ──► Private Amazon S3 Bucket (OAC)
  │
  └── Weather API (/api/weather?city=... or ?lat=...&lon=...)
        └── Amazon CloudFront (/api/*) ──► Amazon API Gateway (HTTP API)
                                              └── AWS Lambda (lambda_function.py)
                                                    ├── OpenWeatherMap Current Weather
                                                    ├── OpenWeatherMap 5-Day Forecast
                                                    └── OpenWeatherMap Geocoding (fallback)
```

- `OPENWEATHER_API_KEY` is stored exclusively in server/Lambda environment variables and never exposed to the browser.
- Frontend requests cache responses in memory for 3 minutes (`Cache-Control: public, max-age=180` on `200 OK`) with a 12-second client timeout.

---

## Quick Start (Run Locally)

### Prerequisites

- **Python 3.10+** (standard library only — no `pip install` needed)
- A free **OpenWeatherMap API key** from [openweathermap.org/api](https://openweathermap.org/api)

### Run with PowerShell (Windows)

```powershell
# 1. Set environment variables for the current session
$env:OPENWEATHER_API_KEY="YOUR_OPENWEATHER_API_KEY"
$env:ALLOWED_ORIGIN="http://127.0.0.1:8080"

# 2. Start the local server
python local_server.py
```

Open **`http://127.0.0.1:8080`** in your browser. `local_server.py` serves the static frontend files and routes `/api/weather` directly to `lambda_function.lambda_handler`.

For troubleshooting and custom port instructions, see [RUN_LOCALLY.md](RUN_LOCALLY.md).

---

## AWS Deployment

WeatherNow is designed for a low-cost / Free-Tier-friendly AWS setup using the AWS Management Console (no IaC required). See the full walkthrough in [DEPLOYMENT.md](DEPLOYMENT.md):

1. **Backend (`lambda_function.zip`):** Deploy `lambda_function.py` to AWS Lambda (`Python 3.12` / `3.13`), configure `OPENWEATHER_API_KEY` and `ALLOWED_ORIGIN`, and expose `GET /api/weather` via Amazon API Gateway (HTTP API).
2. **Frontend (Private S3 + CloudFront):** Upload **only** the 8 public web files (`index.html`, `style.css`, `script.js`, `config.js`, `privacy.html`, `terms.html`, `favicon.svg`, `favicon.ico`) to a private S3 bucket and serve them through CloudFront with Origin Access Control (OAC).
3. **API Routing:** Route `/api/*` in CloudFront to API Gateway (default `apiUrl: '/api/weather'` in `config.js`), or set `window.WEATHERNOW_CONFIG.apiUrl` in `config.js` to your API Gateway invoke URL directly.

---

## Backend API & Environment Variables

### Environment Variables

See [.env.example](.env.example) for the template:

| Variable | Required | Description |
| --- | --- | --- |
| `OPENWEATHER_API_KEY` | Yes | Your OpenWeatherMap API key (kept server-side only). |
| `ALLOWED_ORIGIN` | No | Allowed CORS origin(s), comma-separated, or `*` (defaults to `*`). |
| `PORT` | No | Local development port used by `local_server.py` (defaults to `8080`). |

> **Security:** Never commit real API keys to `.env.example` or upload `.env` files to S3 or GitHub.

### Endpoint

- `GET /api/weather?city=<place>` — Fetches current weather, 24-hour interpolated outlook, 5-day summary, and 48-hour alerts for a city/place name (with geocoding fallback if direct lookup returns 404).
- `GET /api/weather?lat=<lat>&lon=<lon>` — Fetches the same payload for geographic coordinates (`-90 <= lat <= 90`, `-180 <= lon <= 180`).

---

## Project Structure

| File | Purpose |
| --- | --- |
| `index.html` | Main page markup, inline SVG icon sprite, dashboard, forecast, and alert UI. |
| `style.css` | Hand-written component styles (`@layer components`), embedded font, and compiled Tailwind v4 utilities. |
| `script.js` | Frontend state, `/api/weather` client with 3-minute cache, DOM renderers, geolocation, and unit persistence. |
| `config.js` | Runtime API URL configuration (`window.WEATHERNOW_CONFIG.apiUrl`). |
| `lambda_function.py` | AWS Lambda backend handler, OpenWeatherMap integration, hourly interpolation, and alert analyzer. |
| `lambda_function.zip` | Ready-to-upload AWS Lambda deployment package for `lambda_function.py`. |
| `local_server.py` | Local Python development server serving static files and `/api/weather`. |
| `privacy.html`, `terms.html` | Static Privacy Policy and Terms and Conditions pages. |
| `favicon.svg`, `favicon.ico` | Browser tab icons. |
| `.env.example` | Environment variable template for Lambda / local configuration. |
| `RUN_LOCALLY.md` | Detailed local setup and verification guide. |
| `DEPLOYMENT.md` | Step-by-step AWS Management Console deployment guide. |

---

## Notes & Limitations

- **UV Index:** OpenWeatherMap's free `/data/2.5/weather` and `/data/2.5/forecast` endpoints do not return UV index values, so the UV card displays `-- (Unavailable)` unless supplied.
- **Weather Alerts:** Severe-weather alerts are computed by `lambda_function.py` from OpenWeatherMap's 48-hour forecast slots (rain volume/probability, thunderstorm codes, and wind gusts) and are not official government weather warnings.

LIVE WEBSITE
WeatherNow
[Click here to visit WeatherNow](http://weathernow-frontend.s3-website-us-east-1.amazonaws.com/)
