Live Weather Dashboard

A weather website that fetches real-time temperature, weather icons and a 5-day forecast for any city, using the Fetch API. Built with HTML, CSS and JavaScript as Project 04 of the Intercircle web development internship.

Live site: https://likitha220.github.io/weather-dashboard/

Features
Search any city and see its current temperature, conditions, feels-like temperature, humidity and wind speed
Weather icons that match the conditions
5-day forecast with daily high and low temperatures
Switch between °C and °F
Loading message and clear error messages (city not found, no internet)
Remembers the last searched city using localStorage
Responsive layout with automatic light and dark mode
Built with
HTML5
CSS3 (CSS variables, Grid, Flexbox)
Vanilla JavaScript (Fetch API, async/await, DOM manipulation)
Open-Meteo geocoding and forecast APIs (no API key needed)
Hosted on GitHub Pages
How it works
The city name is sent to the Open-Meteo geocoding API, which returns its latitude and longitude.
Those coordinates are sent to the forecast API, which returns the current weather and a 5-day daily forecast.
Weather codes from the API are mapped to a description and an icon, and the results are drawn on the page.
Temperatures are fetched in °C and converted in the browser when you switch to °F.
Run locally
Clone the repository:
git clone https://github.com/likitha220/weather-dashboard.git
Open the folder and double-click index.html in your browser. An internet connection is needed to load the weather data.
Author

Likitha N – GitHub | LinkedIn
