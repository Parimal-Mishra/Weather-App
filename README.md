# Weather App

A modern, responsive web application that delivers real-time weather information for cities around the world. Built with HTML, CSS, and JavaScript, this project offers a clean and intuitive experience while retrieving live data from the OpenWeatherMap API.

## Overview

Weather App is designed to help users quickly access current weather conditions and short-term forecasts for any location. The interface is simple, accessible, and suitable for both personal and professional use.

## Features

- Real-time weather updates for the current location or any searched city
- 5-day weather forecast for selected locations
- An explore section that displays weather information for multiple cities
- Support for adding and viewing additional cities

## Technologies Used

- Frontend: HTML, CSS, JavaScript
- API: [OpenWeatherMap](https://openweathermap.org/)
- Icons: [Font Awesome](https://fontawesome.com/)

## How It Works

The application uses the OpenWeatherMap API to fetch live weather data based on a city name or the user's current location. Once the data is retrieved, it displays the current temperature, humidity, wind speed, and a short weather description. The app also provides a multi-day forecast and an explore section for viewing weather conditions in different cities.

## How to Use

1. Open the app in your browser.
2. Enter a city name in the search bar or allow location access for local weather.
3. View the current weather details and forecast for the selected location.
4. Use the explore section to browse weather information for additional cities.

## Additional Resources

- Geocoding API: https://openweathermap.org/api/geocoding-api
- Current Weather API: https://openweathermap.org/current
- 5-Day Forecast API: https://openweathermap.org/forecast5

## Getting Started

Follow the steps below to run the project locally.

### Prerequisites

- A modern web browser
- An API key from [OpenWeatherMap](https://home.openweathermap.org/api_keys)

### Installation

1. Clone the repository:
```sh
git clone https://github.com/parimal-mishra/weather-app.git
```

2. Navigate to the project directory:
```sh
cd weather
```

3. Replace the placeholder API key in the JavaScript files:
```javascript
let apiKey = "Your API Key";
```

4. Open the project in your browser by launching `index.html`.

## Usage

Enter the name of a city in the search bar and press Enter to view the current weather conditions, including temperature, humidity, wind speed, and other relevant details.

## License

This project is licensed under the MIT License. You are free to use, modify, and distribute this project, provided that appropriate credit is given.


