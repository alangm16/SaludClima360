# SaludClima360

**SaludClima360** is an Android mobile application developed in **Android Studio using Kotlin**, designed to provide real-time weather information and personalized health recommendations based on climate conditions.

The app consumes the **OpenWeatherMap API** to retrieve live weather data such as temperature, humidity, wind speed, sunrise and sunset times. Based on these conditions, the application helps users make better health decisions related to hydration, clothing, outdoor activities, and general wellness.

---

## Features

- Real-time weather data from OpenWeatherMap API
- Displays temperature, humidity, pressure, wind speed, and weather description
- Automatic city weather loading
- Loading indicator while fetching data
- Error handling for network issues
- Navigation Drawer menu
- Internet permission handling
- Asynchronous requests using Kotlin Coroutines
- Clean and responsive UI

---

## Technologies Used

- **Language:** Kotlin  
- **IDE:** Android Studio  
- **API:** OpenWeatherMap API  
- **Networking:** URL Connection  
- **Concurrency:** Kotlin Coroutines  
- **UI:** XML Layouts, Navigation Drawer  
- **Platform:** Android SDK  

---

## Installation & Setup

1. Clone the repository:
   
git clone https://github.com/alangm16/SaludClima360.git
Open the project in Android Studio.

Sync Gradle dependencies.

Replace the API key in the code with your own OpenWeatherMap API key:

kotlin
Copiar código
private val API: String = "YOUR_API_KEY"
Run the application on an emulator or physical device.

How It Works
The app requests Internet permission at runtime.

Weather data is fetched asynchronously from the OpenWeatherMap API.

The JSON response is parsed and displayed in the UI.

A loading spinner is shown while data is being retrieved.

The navigation drawer allows access to different sections (Home, Notifications, Locations, Settings, etc.).

Health recommendations can be expanded based on weather conditions.

Health Recommendation Examples
High temperature → Stay hydrated and avoid long sun exposure.

Strong wind → Wear appropriate clothing.

High humidity → Monitor physical activity intensity.

Low temperature → Dress warmly and limit outdoor exposure.

Future Improvements
Dynamic city selection

GPS location support

Advanced health recommendation engine

Weather forecast (7-day prediction)

Push notifications for extreme weather alerts

UI improvements with Material Design

Multi-language support

Author
Developed by Alan
