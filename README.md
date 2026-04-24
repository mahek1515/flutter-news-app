# Flutter News App

A modern Flutter application that fetches real-time news using the NewsAPI and displays them in a clean, scrollable list with images, titles, and descriptions.

##  Features

* Fetch live news from NewsAPI
* Display news with image, title, date, and description
* Pull-to-refresh functionality
* Loading indicator while fetching data
* Error handling with retry option
* Clean and responsive UI

##  API Used

* https://newsapi.org/
##  Tech Stack

* Flutter
* Dart
* HTTP package
* REST API

##  Dependencies

Add this in your `pubspec.yaml`:

```yaml id="k91lda"
http: ^1.2.0
```

##  API Key Note

This app uses **NewsAPI**, so you need to:

* Get your own API key from https://newsapi.org/
* Replace the `apiKey` value in the code

### Prerequisites

* Flutter SDK installed
* Android Studio / VS Code
* Emulator or physical device

##  How It Works

* Uses `http` package to fetch news from NewsAPI.
* Parses JSON response using `json.decode()`.
* Displays news in a `ListView.builder`.
* Handles loading, error, and empty states.
* Supports pull-to-refresh using `RefreshIndicator`.

##  Future Improvements

* Add category filters (sports, tech, business)
* Add search functionality
* Open full news in browser
* Save favorite articles
* Improve UI with animations and dark mode

##  Author

**Mahek Prajapati**
