# CineVault

CineVault is a Flutter catalog app for browsing TV shows in a polished dark interface. It presents a responsive grid of show cards and detailed pages with ratings, genres, status, runtime, network, dates, popularity, posters, and summaries.

## Overview

The app is built around a local dataset of TVMaze show information. The goal is to make the project easy to evaluate from the first screen: a clean home grid, visual status/rating badges, and a detailed view that organizes each show's metadata clearly.

## Features

- Responsive show grid that adapts to phone, tablet, and wider screens
- Dark cinematic UI with custom colors and rounded cards
- Poster-based show cards with rating, status, genres, year, and network
- Detailed show page with hero poster, gradient overlay, genres, title, and stats
- Show metadata: rating, status, network, runtime, premiered/ended dates, type, language, and popularity
- HTML summary cleanup before displaying descriptions
- Graceful image placeholders when poster loading fails
- Smooth navigation from card to detail screen

## Tech Stack

- Flutter
- Dart
- Material Design
- Local structured data models
- Network images from TVMaze image URLs

## Project Structure

```text
lib/
├── main.dart                     # App startup, theme, and root screen
├── Data/
│   └── shows_data.dart           # Local list of TV show records
├── Model/
│   └── ShowModel.dart            # Show data model and formatting helpers
├── Screens/
│   ├── home_screen.dart          # Responsive grid screen
│   └── detail_screen.dart        # Full show detail screen
└── Widgets/
    └── show_card.dart            # Reusable show card widget
```

## Main Flow

1. `main.dart` starts `CineVaultApp` and applies the dark theme.
2. `HomeScreen` reads `allShows` and renders them in a responsive `GridView`.
3. Each `ShowCard` displays the show poster, rating, status, genres, year, and network.
4. Tapping a card opens `DetailScreen`, which shows the full metadata and summary.
5. `ShowModel` handles JSON parsing, runtime formatting, year extraction, and summary cleanup.

## Getting Started

### Requirements

- Flutter SDK 3.9.2 or newer
- Dart SDK included with Flutter
- Android Studio, VS Code, or another Flutter-compatible IDE

### Run Locally

```bash
git clone https://github.com/dev-momensalman/Move-App.git
cd Move-App
flutter pub get
flutter run
```

## Notes for Reviewers

- The app does not depend on a live API at runtime; show data is stored locally in `lib/Data/shows_data.dart`.
- The most important UI files are `home_screen.dart`, `show_card.dart`, and `detail_screen.dart`.
- The project demonstrates responsive layout decisions through `LayoutBuilder` in the home screen.
- Image URLs are loaded from the dataset, so an internet connection is needed for posters.

## Future Improvements

- Add search and genre filters
- Add favorites or watchlist support
- Replace the local dataset with a live TVMaze API service
- Add deep links to open the TVMaze page directly
- Add widget tests for grid rendering and detail navigation
