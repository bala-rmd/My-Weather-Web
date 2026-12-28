# My Weather Web

Enter a city to check current weather in one view. The app uses the browser Fetch API to request data from OpenWeatherMap and updates the page without a reload.

## Results

| Field | Display |
| --- | --- |
| City | Location returned by the API |
| Temperature | Degrees Celsius |
| Conditions | Weather category, such as clouds or rain |
| Humidity | Percentage |
| Wind speed | Metres per second |

## Run a local demo

You need an OpenWeatherMap key with access to current weather data and a local static file server. The example uses Python 3.

```bash
git clone https://github.com/bala-rmd/My-Weather-Web.git
cd My-Weather-Web
```

For a local test, use your own development key in the `apiKey` variable in `script.js`. Keep that edit local and do not commit it. From the project directory, run:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [the weather app](http://127.0.0.1:8000), enter a city such as Chennai and click **Search**.

## How it works

1. `index.html` provides the city input, search button and results area.
2. `script.js` trims the input, checks for an empty value and requests current weather.
3. The app reads the JSON response and renders the measurements. `style.css` controls the layout.

## Troubleshooting and deployment

An empty search prompts for a city. The current error handler also shows “City not found” for other unsuccessful HTTP responses. If a known city fails, check the API response status and key activation.

Browser JavaScript exposes any embedded key to visitors. Before public deployment, move the weather request to a backend endpoint and keep the provider key in a server-side environment variable. Revoke any previously exposed key.
