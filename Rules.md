## Project Structure
- Follows similar structure to: https://github.com/android/architecture-samples.
- App architecture reference: https://developer.android.com/topic/architecture/intro
- Hilt reference: https://developer.android.com/training/dependency-injection/hilt-android

```
- Note (📌)
- Package (📁)
- Module (📦)
- Interface (🔌)
- Composable (🧩)
- Model (📐)
- View Model (🔄)
- Implementation (🧱)
- Other (📄)

🌴 /app/src/main/java/com/example/timewarp
├── 📄 MainActivity.kt
├── 📄 TimewarpApp.kt
├── 📁 core
│   └── 📁 util
│       └── 📌 Utility functions. Should generally have no dependencies. Can be used throughout the project.
├── 📁 data
│   ├── 📁 firebase
│   │   └── 📌 Firebase related functionality. Might not be strictly necessary.
│   └── 📁 repository
│       ├── 📌 Firebase implementations of model repositories.
│       ├── 🧱 FirebaseExampleRepository.kt
│       ...
├── 📁 di
│   ├── 📌 Dynamically injected modules, that define which implementations should be fetched, and what their lifetimes are.
│   └── 📦 DataModule.kt
├── 📁 domain
│   ├── 📁 model
│   │   ├── 📌 Models. Data structures & state.
│   │   │── 📐 ExampleModel.kt 
│   │   ...
│   └── 📁 repository
│       ├── 📌 Interfaces that define repositories that our view models interact with.
│       ├── 🔌 ExampleRepository.kt
│       ...
├── 📁 feature
│   ├── 📁 example
│   │   ├── 📌 Screen, view model for screen, and any additional members that are necessary. Viewmodel should be sufficient in most cases.
│   │   ├── 🧩 ExampleScreen.kt
│   │   └── 🔄 ExampleViewModel.kt
│   ├── 📁 ...
│   ...
├── 📁 navigation
│   ├── 📌 App navigation defined here for all screens. No need to user containers and pass singletons using hilt.
│   ├── 📄 AppNavHost.kt
│   └── 📄 Screen.kt
└── 📁 ui
    ├── 📁 component
    │   └── 📌 Ui components that can be shared across screens, and do not have dependencies. Ex. pill.
    └── 📁 theme
        ├── 📄 Color.kt
        ├── 📄 Theme.kt
        ├── 📄 Type.kt
        └── ...
```

## Documentation Guidelines
Rules...

## Testing Guidelines
Rules...

## Issue Rules
- Make sure to update both the product backlog, and issue labels.
Rules...

## Commit Rules
Rules...

## Pull Rules
Rules...