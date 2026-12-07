# 🌤️ Weather App

\<p align="center">   \<img src="[https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge\&logo=html5\&logoColor=white)" alt="HTML5">   \<img src="[https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge\&logo=css3\&logoColor=white)" alt="CSS3">   \<img src="[https://img.shields.io/badge/JavaScript-ES6-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?style=for-the-badge\&logo=javascript\&logoColor=black)" alt="JavaScript">   \<img src="[https://img.shields.io/badge/API-Open--Meteo-00AEEF?style=for-the-badge](https://img.shields.io/badge/API-Open--Meteo-00AEEF?style=for-the-badge)" alt="Open-Meteo"> \</p>

\<p align="center">   A modern, responsive Weather Application that allows users to search for any city worldwide and explore its current weather conditions in real time. \</p>

\<p align="center">   \<a href="[https://pugazh-ppk.github.io/weather-\_app/](https://pugazh-ppk.github.io/weather-_app/)">\<strong>🌐 Live Demo\</strong>\</a> •   \<a href="[https://github.com/pugazh-ppk/weather-\_app](https://github.com/pugazh-ppk/weather-_app)">\<strong>📂 GitHub Repository\</strong>\</a> \</p>

---

## 📸 Project Preview

\<p align="center">   \<img src="screenshots/weather-app.png" alt="Weather App Screenshot" width="85%"> \</p>

*The application features a modern dark-themed interface with a glassmorphism-inspired design, city search functionality and dynamic weather information.*

---

## ✨ Features

- 🌍 **Global City Search** – Search weather information for cities around the world.
- 🌡️ **Live Temperature** – Display current temperature in Celsius.
- ☁️ **Weather Conditions** – Display weather descriptions with dynamic emoji icons.
- 💧 **Humidity Information** – View relative humidity percentages.
- 💨 **Wind Speed** – Display wind speed in km/h.
- 🌡️ **Feels Like Temperature** – Check the apparent temperature.
- ⚡ **Real-Time API Integration** – Fetch current weather information using Open-Meteo.
- 🔄 **Loading Indicator** – Display loading status while retrieving weather data.
- ⚠️ **Error Handling** – Handle invalid city names and API errors.
- 📱 **Responsive Interface** – Adapt the layout for smaller screens.

---

## 🛠️ Technologies Used

| Technology               | Purpose                               |
| ------------------------ | ------------------------------------- |
| HTML5                    | Application structure                 |
| CSS3                     | Styling, layout and responsive design |
| JavaScript (ES6)         | Application functionality             |
| Fetch API                | API communication                     |
| Open-Meteo Geocoding API | City search and coordinates           |
| Open-Meteo Weather API   | Current weather information           |

---

## 🌐 API Integration

This project uses the Open-Meteo platform to retrieve weather information.

### 1. Geocoding API

Converts the entered city name into geographical coordinates (latitude and longitude).

**Endpoint:**

```text
https://geocoding-api.open-meteo.com/v1/search
```

### 2. Weather Forecast API

Retrieves current weather information using the city's geographical coordinates.

**Endpoint:**

```text
https://api.open-meteo.com/v1/forecast
```

### Weather Data Retrieved

- Temperature
- Relative Humidity
- Apparent Temperature
- Weather Code
- Wind Speed

**API Documentation:**

- [Open-Meteo Geocoding API](https://open-meteo.com/en/docs/geocoding-api)
- [Open-Meteo Weather API](https://open-meteo.com/en/docs)

**Note:** Open-Meteo does not require an API key for its free non-commercial API.

---

## 📂 Project Structure

```text
weather-_app/
│
├── index.html
│
├── README.md
│
└── screenshots/
    └── weather-app.png
```

The HTML file contains the application's HTML structure, internal CSS styles and JavaScript functionality.

---

## 🚀 Getting Started

Follow these instructions to run the project locally.

### Prerequisites

- A modern web browser.
- Internet connection to access the weather APIs.
- A code editor such as Visual Studio Code (optional).

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/pugazh-ppk/weather-_app.git
```

**2. Navigate to the project directory**

```bash
cd weather-_app
```

**3. Open the project**

Open `index.html` in your preferred web browser.

**4. Search for a city**

- Enter a city name in the search box.
- Click the Search button.
- View the current weather information.

---

## 💡 JavaScript Concepts Implemented

This project demonstrates practical implementation of:

- ES6 Arrow Functions
- Async/Await
- Fetch API
- Promises
- Object Destructuring
- DOM Manipulation
- Event Listeners
- Try, Catch and Finally
- Dynamic UI Updates
- API Integration

---

## 🔮 Future Enhancements

- 5-day weather forecast.
- Automatic location detection.
- Celsius and Fahrenheit conversion.
- Weather animations.
- Dark and light theme switching.
- Weather history.
- Additional weather information.

---

## 🎯 Project Objective

The objective of this project is to develop a functional weather application while gaining practical experience in frontend web development, JavaScript programming, asynchronous operations and third-party API integration.

---

## 👨‍💻 Developer

**PUGAZHENTHI R**

Electronics and Communication Engineering Student
Aspiring Software Developer

- GitHub: [@pugazh-ppk](https://github.com/pugazh-ppk)
- Project Repository: [Weather App](https://github.com/pugazh-ppk/weather-_app)
- Live Website: [View Weather App](https://pugazh-ppk.github.io/weather-_app/)

---

## 🙏 Acknowledgements

Special thanks to [Open-Meteo](https://open-meteo.com/) for providing accessible weather and geocoding APIs.

Weather data is provided under the [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) licence.

---

\<p align="center">
&#x20; ⭐ If you find this project interesting, consider giving the repository a star!
\</p>

\<p align="center">
&#x20; Made with ❤️ by PUGAZHENTHI R
\</p>
