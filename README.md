# 🌦️ Weather App
 
**A Flutter weather app that lets you search any city and shows today's weather with a background and theme that change to match the conditions.**
 
<p align="center">
  <img src="screenshots/1.png" width="260" alt="Screenshot 1" />
  <img src="screenshots/2.png" width="260" alt="Screenshot 2" />
  <img src="screenshots/3.png" width="260" alt="Screenshot 3" />
</p>
 
---
 
## Features
 
- **Search any city** by name and get its weather instantly, loaded live from [WeatherAPI](https://www.weatherapi.com/)
- **Today's weather at a glance:** city name, last update time, condition icon, average temperature, max and min temperature, and the condition text (Sunny, Cloudy, Light rain, ...)
- **Dynamic theme:** the app bar, the input borders and the screen gradient change color based on the current condition (sunny, cloudy, rainy, snowy, ...)
- **Friendly empty state** ("Start searching a city now") before the first search
- **Loading indicator** while data is fetched and an **error message** when a request fails
- **Input validation:** searching with an empty field shows a SnackBar instead of sending a request
- **Custom splash screen** and launcher icon
 
## Tech stack
 
| Area | Technology |
|---|---|
| Framework | **Flutter** / **Dart** |
| Networking | **Dio** → WeatherAPI `forecast.json` endpoint |
| State management | **flutter_bloc** (Cubit) |
| Splash and icon | `flutter_native_splash`, `flutter_launcher_icons` |
 
## How it works
 
```
 Search page ──► WeatherCubit ──► Weatherservice (Dio) ──► WeatherAPI /v1/forecast.json
                     │                                              │
                     │                                              ▼
                     │                              JSON ──► WeatherModel
                     ▼
   Loading / Success / Fail states ──► Home page ──► WithData | NoData | error text
                     │
                     └─► ThemeManager + getColor(status) ──► app bar, borders, gradient
```
 
When you search for a city, `WeatherCubit` emits a loading state, asks `Weatherservice` for the forecast and parses today's data into a `WeatherModel` (city, update time, icon, average, max and min temperature, condition). The home screen listens to the cubit and shows the right widget for each state. `getColor` maps the condition text to a color, and `ThemeManager` uses it to rebuild the app theme every time the weather changes.
 
## Project structure
 
```
lib/
├── Cubits/      # get_weather_cubit and its states
├── Models/      # WeatherModel
├── services/    # WeatherService.dart: WeatherAPI requests
├── screens/     # home_page, search_page, WithData, NoData
├── widgets/     # custom_themData.dart (dynamic theme)
├── helper/      # getColorFun.dart (condition → color)
└── main.dart    # app entry and splash screen
```
 
## Getting started
 
**Prerequisites:** [Flutter SDK](https://docs.flutter.dev/get-started/install), an emulator or device, and a free API key from [weatherapi.com](https://www.weatherapi.com/signup.aspx).
 
```bash
git clone https://github.com/AhmedHossamEissa1/weather-app.git
cd weather-app
flutter pub get
```
 
Put your own key in `lib/services/WeatherService.dart` (the `apikey` field), then run:
 
```bash
flutter run
```
 
> Never commit a real API key to a public repository. See the next section for how to move it out of the code.
 
## Known limitations and next steps
 
- [ ] The **API key is hardcoded** in `WeatherService.dart` and committed to the repo. Revoke it, generate a new one and pass it at run time with `--dart-define=WEATHER_API_KEY=...`
- [ ] The request uses plain **`http://`**. Switch to `https://`
- [ ] **Every error looks the same:** a wrong city name, no internet and a server error all show "Oops, there is an error". Handle each case with its own message
- [ ] Only **today's** data is shown, although the API returns a multi-day forecast. Add hourly and 3 to 7 day forecasts
- [ ] Temperatures have **no unit** on screen and are always in Celsius. Show °C / °F and add a switch
- [ ] The update time is not zero-padded (e.g. `9:5` instead of `09:05`)
- [ ] Add **current location** (GPS) and remember the last searched city
- [ ] `WeatherCubit` receives a `Weatherservice` but creates a new one inside `getWeatherCubit`. Use the injected service so the cubit can be tested
- [ ] The splash screen waits a fixed 3 seconds. Remove the delay or tie it to real startup work
- [ ] The weather PNGs in `assets/images/` (clear, cloudy, rainy, snow, thunderstorm) are not used yet. Use them as local icons or remove them
- [ ] Add tests for the service, the model and the cubit
 
## Author
 
**Ahmed Hossam**
[Portfolio](https://ahmedhossameissa1.github.io/my-portfolio/) · [GitHub](https://github.com/AhmedHossamEissa1) · [LinkedIn](https://www.linkedin.com/in/ahmed-hossam-a426aa2b1/)
 
