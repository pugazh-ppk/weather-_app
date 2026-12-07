🌤️ Weather App
HTML5  |  CSS3  |  JavaScript ES6  |  Open-Meteo API
A modern, responsive Weather Application that allows users to search for any city worldwide and explore its current weather conditions in real time.
Live Demo: https://pugazh-ppk.github.io/weather-_app/   |   GitHub: https://github.com/pugazh-ppk/weather-_app
📸 Project Preview
<img width="1026" height="500" alt="image" src="https://github.com/user-attachments/assets/36bff560-b3c2-4b44-9dc9-2b590a4cb4e5" />

 
The application features a dark-themed interface, city search and dynamic weather information.
✨ Features
•	🌍 Global City Search – Search weather information for cities around the world.
•	🌡️ Live Temperature – Display current temperature in Celsius.
•	☁️ Weather Conditions – Display weather descriptions with dynamic emoji icons.
•	💧 Humidity Information – View relative humidity percentages.
•	💨 Wind Speed – Display wind speed in km/h.
•	🌡️ Feels Like Temperature – Check the apparent temperature.
•	⚡ API Integration – Fetch current weather information using Open-Meteo.
•	🔄 Loading Indicator – Display loading status while retrieving weather data.
•	⚠️ Error Handling – Handle invalid city names and API errors.
•	📱 Responsive Interface – Adapt the layout for smaller screens.
🛠️ Technologies Used
Technology	Purpose
HTML5	Application structure
CSS3	Styling, layout and responsive design
JavaScript (ES6)	Application functionality
Fetch API	API communication
Open-Meteo Geocoding API	City search and coordinates
Open-Meteo Weather API	Current weather information
🌐 API Integration
This project uses the Open-Meteo platform to retrieve weather information.
1. Geocoding API
Converts the entered city name into geographical coordinates (latitude and longitude).
Endpoint: https://geocoding-api.open-meteo.com/v1/search
2. Weather Forecast API
Retrieves current weather information using the city's geographical coordinates.
Endpoint: https://api.open-meteo.com/v1/forecast
Weather Data Retrieved
Temperature • Relative Humidity • Apparent Temperature • Weather Code • Wind Speed
API Documentation:
Geocoding: https://open-meteo.com/en/docs/geocoding-api
Forecast: https://open-meteo.com/en/docs
Note: No API key is required for the Open-Meteo endpoints used in this project. The free service is intended for non-commercial use; check the provider's terms for your use case.
📂 Project Structure
weather-_app/
├── index.html
├── README.md
└── screenshots/
    └── weather-app.png
The HTML file contains the application's HTML structure, internal CSS styles and JavaScript functionality.
🚀 Getting Started
Prerequisites
A modern web browser and an internet connection to access the weather APIs.
Installation
1.	Clone the repository: git clone https://github.com/pugazh-ppk/weather-_app.git
2.	Open the project folder: cd weather-_app
3.	Open index.html in your preferred web browser.
4.	Enter a city name, click Search and view the current weather information.
💡 JavaScript Concepts Implemented
ES6 Arrow Functions • Async/Await • Fetch API • Promises • Object Destructuring • DOM Manipulation • Event Listeners • Try, Catch and Finally • Dynamic UI Updates • API Integration
🔮 Future Enhancements
•	5-day weather forecast
•	Automatic location detection
•	Celsius and Fahrenheit conversion
•	Weather animations
•	Dark and light theme switching
•	Weather history and additional weather information
🎯 Project Objective
The objective of this project is to develop a functional weather application while gaining practical experience in frontend web development, JavaScript programming, asynchronous operations and third-party API integration.
👨‍💻 Developer
PUGAZHENTHI R
Electronics and Communication Engineering Student | Aspiring Software Developer
GitHub: https://github.com/pugazh-ppk
Project Repository: https://github.com/pugazh-ppk/weather-_app
Live Website: https://pugazh-ppk.github.io/weather-_app/
🙏 Acknowledgements
Special thanks to Open-Meteo (https://open-meteo.com/) for providing weather and geocoding APIs. Review the provider's terms and attribution requirements: https://open-meteo.com/en/terms
⭐ If you find this project interesting, consider giving the repository a star!
Made with ❤️ by PUGAZHENTHI R
