# Budget Tracker App Prototype

This is a fully functional Budget Tracker application built with Kotlin and Jetpack Compose for Android. It uses RoomDB for local data persistence and follows modern Android development practices.

## Features

- **User Authentication**: Secure login and signup system using local database.
- **Category Management**: Create and manage custom categories for expenses.
- **Expense Tracking**: Log expenses with description, amount, date, time (start/end), and category.
- **Photo Attachments**: Optionally attach images to expense entries.
- **Budget Goals**: Set minimum and maximum monthly spending goals using interactive sliders.
- **Expense History**: Filter and view expenses within a user-selectable period.
- **Category Analysis**: View total spending breakdowns by category for specific periods.
- **Offline First**: All data is stored locally using Room (SQLite).

## Technical Stack

- **Language**: Kotlin
- **UI Framework**: Jetpack Compose
- **Architecture**: MVVM (Model-View-ViewModel)
- **Database**: Room Persistence Library
- **Image Loading**: Coil
- **Navigation**: Jetpack Navigation Compose
- **CI/CD**: GitHub Actions for automated builds

## Getting Started

1. Clone the repository.
2. Open the project in Android Studio (Ladybug or newer).
3. Sync Gradle and run the app on an emulator or physical device.

## Video Demonstration

[Link to Video Presentation](https://youtube.com/link_to_your_video) (Replace with your actual link)

## GitHub Actions

The project includes a `.github/workflows/build.yml` file that automatically builds the APK on every push to the `main` branch.

## References

- [Android Room Documentation](https://developer.android.com/training/data-storage/room)
- [Jetpack Compose Navigation](https://developer.android.com/jetpack/compose/navigation)
- [GitHub Actions for Android](https://github.com/marketplace/actions/automated-build-android-app-with-github-action)
