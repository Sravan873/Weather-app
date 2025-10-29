🌦️ Weather App
A modern and responsive Weather Application built using HTML, CSS, and JavaScript. It fetches real-time weather data using the " OpenWeatherMap API " and presents it with a clean and user-friendly interface.
🔗Live Demo: [Weather App](https://sravan873.github.io/Weather-app/)

🌟 Features
✅ Search weather by city name  
✅ Displays:
- 🌡️ Temperature (°C)
- ☁️ Weather condition
- 💧 Humidity (%)
- 🌬️ Wind speed (km/h)
- 🌇 City and country information
✅ Responsive design — works across devices  
✅ Error handling for invalid city names  
✅ Minimal and clean UI for better UX

## 🛠️ Technologies Used
| Technology         | Description                             |
|--------------------|-----------------------------------------|
| HTML5              | Markup for the webpage                  |
| CSS3               | Styling using Flexbox and media queries |
| JavaScript         | Fetching API data and DOM manipulation  |
| OpenWeatherMap API | Real-time weather data source           |

🔧 Project Structure
Weather-App/
│
├── index.html # Main HTML file
├── style.css # Styling for the application
├── script.js # JavaScript logic
└── README.md # Project documentation

🚀 Installation

To run this project locally:
1. Clone the repository
git clone https://github.com/sannith18/Weather-App.git

Navigate to the project directory
cd Weather-App

Open index.html in your browser,
start index.html  # For Windows
# or
open index.html   # For macOS

🔑 API Key Setup
To fetch real-time weather data, you need an API key from OpenWeatherMap.

Steps:
Go to https://openweathermap.org/ and sign up.
Navigate to API > Current Weather Data, and click Subscribe (Free plan is enough).
Copy the API key from your dashboard.
In the script.js file, find the line:

javascript
const apiKey = "your_api_key_here";
Replace it with:
javascript
const apiKey = "YOUR_ACTUAL_API_KEY";

🌐 Deployment
This app is deployed using GitHub Pages.
To deploy your version:
Push your code to a GitHub repository.
Navigate to the Repository Settings > Pages section.
Select the branch (e.g., main) and root folder (/ or /docs).

GitHub will generate a public URL like:
https://your-username.github.io/Weather-App/

📈 Future Enhancements
 🌡️ Temperature unit toggle (°C ↔️ °F)
 📍 Auto-detect user's current location (using Geolocation API)
 🕔 Display local time of the searched city
 ⛅ 5-day weather forecast view
 🎨 Add background images based on weather conditions (rainy, sunny, etc.)
 Dark/Light mode toggle

🤝 Contributing
Contributions are welcome!
If you'd like to improve this project:
Fork the repository
Create your branch:

git checkout -b feature-new-feature
Commit your changes
Push to the branch
Create a Pull Request

📄 License
This project is licensed under the MIT License.

🙌 Acknowledgements
OpenWeatherMap API for weather data

Font Awesome for icons (if used)

GitHub Pages for free hosting
