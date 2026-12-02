# Aether Weather

**A premium, real-time weather intelligence dashboard built with Django.**
Aether Weather delivers live conditions, hourly and daily forecasts, interactive
precipitation radar, air quality, UV and sun data, astronomy information, and an
AI-powered weather assistant — all served through a fast, glassmorphism-style
single-page interface with dynamic light/dark theming.

- **Live demo:** [https://eetherweather.pythonanywhere.com/](https://eetherweather.pythonanywhere.com/)
- **Repository:** [https://github.com/Kaviyarasan-trader/eether-weather-app](https://github.com/Kaviyarasan-trader/eether-weather-app)

---

## Overview

Aether Weather is a full-stack Django application that aggregates data from
multiple weather providers and presents it through a responsive,
mobile-first dashboard. The frontend is a lightweight vanilla-JS SPA that
swaps page fragments without full reloads, while all secrets (API keys,
OpenRouter key) stay server-side and are never exposed to the browser.

Location is strictly opt-in: nothing is requested or fetched on page load.
Weather data is only loaded after the visitor clicks **Enable Location**
(browser Geolocation API — no IP-based geolocation for weather) or manually
searches for a city.

---

## Features

### Dashboard & weather data
- **Live conditions** — current temperature, feels-like, humidity, pressure,
  wind, visibility, dew point, sunrise/sunset with a live sun-progress track.
- **Hourly trends** — scrollable hourly tiles with temperature, precipitation
  probability, and wind.
- **Daily outlook** — multi-day forecast cards with expandable details.
- **Forecast page** — daily outlooks, temperature ranges, precipitation trends.
- **Rain probability & wind** — dedicated chart views built on live forecast data.

### Maps & environment
- **Interactive radar** — RainViewer precipitation radar with a frame slider
  for animating recent scans, plus proxied map tile layers.
- **Air quality** — pollutant levels (PM2.5, PM10, etc.) with AQI scale and
  health guidance.
- **UV & Sun** — current UV observation, protection guidance, and sun timings.
- **Astronomy** — calculated sun path, daylight duration, and lunar phase.
- **Alerts** — official severe-weather alerts where NOAA coverage exists;
  an explicit "unavailable" state elsewhere.

### Assistant & personalization
- **Weather assistant** — an AI chat powered by OpenRouter that answers
  questions (rain, travel, best time outside) using only live forecast data.
  Requires `OPENROUTER_API_KEY`; without it the assistant shows a clear
  configuration message.
- **Saved locations** — add, de-duplicate, select, and remove cities; stored
  per-browser in `localStorage` so choices never leak between visitors.
- **Units** — Celsius/Fahrenheit, km or miles, 12/24-hour clock.
- **Language** — English, Español, Français, Deutsch interface labels.
- **Notifications** — browser notifications for rain chance, severe alerts,
  and poor air quality, with a configurable rain threshold.
- **Theme** — auto light/dark mode based on the user's local time
  (6 AM–6 PM light, otherwise dark) using IP-geolocation timezone detection
  with a browser `Intl` fallback; manual Light/Dark toggles apply instantly
  for the session.

### Engineering
- **SPA-style navigation** — Django serves page fragments (`?partial=1`) that
  are swapped client-side with cache-friendly headers.
- **Server-side caching** — `LocMemCache` with per-endpoint TTLs; weather
  API calls never hit the provider on every request.
- **Private API keys** — OpenWeatherMap, CARTO, and OpenRouter credentials
  are read from environment variables and never sent to the client.
- **Responsive design** — collapsible sidebar, bottom navigation on mobile,
  and touch-friendly controls throughout.
- **Admin** — Django admin styled with `django-jazzmin`.

---

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Python, Django, SQLite |
| Frontend | HTML5, CSS3 (custom design system), vanilla JavaScript |
| Maps | Leaflet.js, CARTO basemaps, RainViewer radar tiles |
| Charts | Custom canvas chart helpers (`static/js/charts.js`) |
| Fonts/Icons | Inter, Font Awesome 6 (CDN) |
| Auth/Admin | Django auth, django-jazzmin |
| Static files | WhiteNoise (compressed, cached) |
| AI | OpenRouter API (`openai/gpt-4o-mini` by default) |
| Data providers | OpenWeatherMap, RainViewer, NOAA, ipapi.co (timezone) |

Declared Python dependencies (`requirements.txt`): `django`,
`django-jazzmin`, `requests`, `gunicorn`, `whitenoise`,
`google.generativeai`, `pymupdf`.

---

## Project structure

```
├── manage.py                  # Django management entry point
├── build.sh                   # Production build: pip install, collectstatic, migrate
├── requirements.txt           # Python dependencies
├── .env.example               # Environment variable template (copy to .env)
├── MyProject/                 # Django project package
│   ├── settings.py            # Settings, env loading, cache, static files config
│   ├── urls.py                # Root URLconf (admin + app routes)
│   ├── wsgi.py / asgi.py
├── WeatherApp/                # Main application
│   ├── views.py               # Page views (dashboard, forecast, radar, ...)
│   ├── api.py                 # JSON API endpoints (weather, search, radar, ...)
│   ├── models.py              # City (legacy saved locations), Preference (settings)
│   ├── form.py                # CityForm (no-JS fallback for adding a city)
│   ├── admin.py               # Admin registrations
│   └── services/
│       ├── weather.py         # OpenWeatherMap client, data builders, radar tiles
│       ├── astronomy.py       # Sun path, daylight, lunar phase calculations
│       ├── insights.py        # Rule-based weather insights + assistant context
│       └── openrouter.py      # OpenRouter client for the AI assistant
├── templates/                 # Django templates (index.html base + page templates)
├── static/
│   ├── css/app.css            # Full design system (themes, components, atmosphere)
│   ├── js/app.js              # SPA logic, rendering, theme, locations, radar
│   ├── js/charts.js           # Canvas chart helpers
│   └── img/og-weather-preview.jpg  # LinkedIn/Open Graph preview image
└── staticfiles/               # collectstatic output (gitignored)
```

---

## Installation & setup

### Prerequisites
- Python 3.10+
- pip

### 1. Clone the repository

```bash
git clone https://github.com/Kaviyarasan-trader/eether-weather-app.git
cd eether-weather-app
```

### 2. Create a virtual environment and install dependencies

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
```

### 3. Configure environment variables

```bash
cp .env.example .env   # Windows: copy .env.example .env
```

Edit `.env` and set the values:

| Variable | Required | Description |
|---|---|---|
| `DJANGO_SECRET_KEY` | Yes | Long random secret for Django. Generate with `python -c "import secrets; print(secrets.token_urlsafe(50))"` |
| `WEATHER_API_KEY` | Yes | OpenWeatherMap API key |
| `WEATHER_API_BASE` | No | Defaults to `https://api.openweathermap.org` |
| `WEATHER_TILE_BASE` | No | Defaults to `https://tile.openweathermap.org` |
| `WEATHER_ONECALL_KEY` | No | Only for paid OpenWeatherMap One Call plans |
| `CARTO_API_KEY` | No | CARTO basemap key for radar/satellite layers |
| `OPENROUTER_API_KEY` | No | Enables the AI Weather Assistant; app works without it |
| `OPENROUTER_MODEL` | No | Defaults to `openai/gpt-4o-mini` |
| `DEBUG` | No | `True` for local development only |

> `.env` is gitignored. Keys are read server-side only and are never exposed
> to the browser.

### 4. Run migrations and start the server

```bash
python manage.py migrate
python manage.py runserver
```

Open [http://127.0.0.1:8000/](http://127.0.0.1:8000/).

---

## Admin access

Create a superuser to manage saved cities and preferences:

```bash
python manage.py createsuperuser
```

Then visit [http://127.0.0.1:8000/admin/](http://127.0.0.1:8000/admin/)
(Jazzmin-themed admin panel).

---

## Deployment (PythonAnywhere)

The live site runs on PythonAnywhere at
[https://eetherweather.pythonanywhere.com/](https://eetherweather.pythonanywhere.com/).

Typical deployment flow:

```bash
# On PythonAnywhere (in the web app directory)
git pull
source /home/<user>/<venv>/bin/activate   # or: workon <venv>
pip install -r requirements.txt
python manage.py collectstatic --noinput
python manage.py migrate
```

Then reload the web app from the **Web** tab (or `touch /var/www/<user>_<domain>_wsgi.py`).

- `build.sh` performs `pip install`, `collectstatic`, and `migrate` in one step.
- WhiteNoise serves compressed static assets with `WHITENOISE_MAX_AGE = 3600`.
- A dedicated `static/img/og-weather-preview.jpg` (1200×630) powers the
  LinkedIn/Open Graph preview; Open Graph and Twitter Card meta tags are in
  `templates/index.html`.

---

## Data sources & honest limitations

- **Forecast depth:** the OpenWeatherMap plan provides a rolling ~5-day
  forecast in 3-hour steps. The UI shows the real forecast depth and never
  invents longer-range data.
- **Radar:** frames are real RainViewer observations; map tiles are proxied
  through Django so API keys stay private.
- **Alerts:** official alerts appear only where NOAA coverage exists; other
  regions show an explicit unavailable message.
- **Assistant:** powered by OpenRouter; set `OPENROUTER_API_KEY` to enable it.
  Without the key the assistant responds with a configuration notice rather than
  inventing answers.
- **Location:** browser Geolocation API only — no IP-based location lookup for
  weather. Permission guidance is shown if access is denied.
- **Per-visitor state:** selected city, theme, saved cities, and search
  history live in namespaced `localStorage` keys; they never leak between
  visitors or into the database.

---

## License

Private project — all rights reserved.
