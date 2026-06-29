#  Weather Dashboard

A clean, fast, no-API-key-needed weather dashboard built with vanilla **HTML, CSS & JavaScript**. Search any city in the world and get live current-weather data — temperature, wind, humidity, pressure, sunrise/sunset, and more — powered by the free **Open-Meteo** API.

##  Features

-  **City search** — type any city name and get instant results
-  **Smart disambiguation** — if multiple places share a name (e.g. *Sydney*), you're shown a picker; or type `City, Country` to jump straight to the right one
-  **Quick-access shortcuts** — one-tap buttons for popular cities (London, Sydney, Cambridge, Mumbai, etc.)
-  **°C / °F toggle** — switch units instantly
-  **Detailed current conditions** — humidity, wind speed, visibility, atmospheric pressure, cloud cover
-  **Humidity comfort gauge** — visual Dry → Comfortable → Humid indicator
-  **Sunrise & sunset times** — shown in local time for the searched location
-  **Min / Max temperature** — daily range at a glance
-  **No API key required** — uses the free, open Open-Meteo API
-  **Fully responsive** — works on desktop, tablet, and mobile

##  Tech Stack

| Layer | Technology |
|---|---|
| Markup | HTML5 |
| Styling | CSS3 |
| Logic | Vanilla JavaScript (ES6+, `async`/`await`, Fetch API) |
| Weather Data | [Open-Meteo Forecast API](https://open-meteo.com/) |
| Geocoding | Open-Meteo Geocoding API |
| Hosting | GitHub Pages |

No frameworks, no build step, no dependencies — just open it in a browser.

##  Getting Started

### Run it locally

```bash
# 1. Clone the repository
git clone https://github.com/sejalpatil28/Weather-Dashboard.git

# 2. Move into the project folder
cd Weather-Dashboard

# 3. Open it directly...
open index.html        # macOS
start index.html       # Windows

# ...or serve it locally (recommended, avoids CORS quirks)
npx serve .
# then visit http://localhost:3000
```

No API key, `.env` file, or build step needed — it works straight out of the box.

### Live Version

Just visit  **https://sejalpatil28.github.io/Weather-Dashboard/**


##  How It Works

1. **Geocoding** — the city name you type is sent to Open-Meteo's Geocoding API to resolve it into latitude/longitude (and to detect duplicate place names).
2. **Forecast fetch** — those coordinates are used to call the Open-Meteo Forecast API for current conditions.
3. **Render** — the JSON response is parsed and the DOM is updated dynamically (temperature, humidity, wind, pressure, sunrise/sunset, etc.) without reloading the page.

```js
// Simplified flow
const geo = await fetch(`https://geocoding-api.open-meteo.com/v1/search?name=${city}`);
const { latitude, longitude } = (await geo.json()).results[0];

const weather = await fetch(
  `https://api.open-meteo.com/v1/forecast?latitude=${latitude}&longitude=${longitude}&current=temperature_2m,relative_humidity_2m,wind_speed_10m`
);
const data = await weather.json();
```

##  Roadmap

- [ ] Add 5–7 day forecast view
- [ ] Add geolocation ("use my current location") support
- [ ] Search history (localStorage)
- [ ] Dark mode toggle
- [ ] Animated weather backgrounds based on condition

##  Contributing

Contributions, issues, and feature requests are welcome!

1. Fork the project
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request



 Author

**Sejal Patil**
- GitHub: [@sejalpatil28](https://github.com/sejalpatil28)

---

If you found this project useful, consider giving it a star on GitHub!
