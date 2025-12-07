# LoginNavigationApp

## Features

This app includes two complete implementations:

### 1. XML-Based Implementation
- **LoginActivity**: Login screen with username and password fields
- **WelcomeActivity**: Welcome screen displaying the logged-in username
- Uses traditional XML layouts and Activities
- Navigation via Intents

### 2. Jetpack Compose Implementation
- **ComposeLoginScreen**: Login screen built with Compose
- **ComposeWelcomeScreen**: Welcome screen built with Compose
- Uses Navigation Compose for screen navigation
- Modern declarative UI with state management

## Project Structure

```
app/
├── src/main/
│   ├── java/com/example/loginnavigationapp/
│   │   ├── MainActivity.kt          # Compose implementation
│   │   ├── LoginActivity.kt        # XML-based login
│   │   └── WelcomeActivity.kt     # XML-based welcome
│   ├── res/
│   │   ├── layout/
│   │   │   ├── activity_login.xml
│   │   │   └── activity_welcome.xml
│   │   └── values/
│   │       ├── strings.xml
│   │       ├── colors.xml
│   │       └── themes.xml
│   └── AndroidManifest.xml
```

## Requirements

- Android Studio Hedgehog (2023.1.1) or later
- Minimum SDK: 24 (Android 7.0)
- Target SDK: 34 (Android 14)
- Kotlin 1.9.0+

## How to Use

### XML Implementation
1. Launch the app - it will start with `MainActivity` (Compose version)
2. To test XML version, you can launch `LoginActivity` directly from Android Studio or modify the launcher activity in `AndroidManifest.xml`

### Compose Implementation
1. The app launches with `MainActivity` which shows the Compose login screen
2. Enter username and password
3. Click "Login" - if fields are empty, a Snackbar will appear
4. If valid, navigate to welcome screen
5. Click "Logout" to return to login screen

## Key Components

### XML Version
- **Input Validation**: Checks if username and password fields are not empty
- **Toast Messages**: Shows "Please fill all fields" when validation fails
- **Intent Navigation**: Passes username via Intent extras
- **Activity Lifecycle**: Uses `finish()` to return to login screen

### Compose Version
- **State Management**: Uses `remember { mutableStateOf() }` for form fields
- **Navigation**: Uses `rememberNavController()` and Navigation Compose
- **Snackbar**: Shows validation errors using Material3 Snackbar
- **Parameter Passing**: Username passed via navigation route arguments

## Dependencies

- AndroidX Core KTX
- Jetpack Compose (UI, Material3, Navigation)
- Material Components
- AndroidX AppCompat
- ConstraintLayout

## Building the Project

1. Open the project in Android Studio
2. Sync Gradle files
3. Build and run on an emulator or physical device

## Notes

- Both implementations are fully functional and independent
- The XML version uses Activities, while Compose version uses a single Activity with Navigation
- Default launcher is set to `MainActivity` (Compose version)
- To test XML version, change the launcher activity in `AndroidManifest.xml` to `LoginActivity`
