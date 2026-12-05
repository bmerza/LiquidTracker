# Liquid Tracker

A minimal, offline-first hydration tracker for iPhone and iPad, built with SwiftUI.

Liquid Tracker helps you hit a daily water goal with one-tap logging, a live progress
ring, a drink history, and gentle local reminders when it has been a while since your
last glass.

![Swift](https://img.shields.io/badge/Swift-5.0-orange?logo=swift&logoColor=white)
![SwiftUI](https://img.shields.io/badge/SwiftUI-iOS%2018.1%2B-blue?logo=swift&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-iPhone%20%7C%20iPad-lightgrey?logo=apple&logoColor=white)
![License](https://img.shields.io/badge/License-GPLv3-blue)

## Screenshots

| Home | History | Settings |
| :---: | :---: | :---: |
| ![Home screen with progress ring and quick add buttons](docs/screenshots/home.png) | ![History screen with drink log and summary](docs/screenshots/history.png) | ![Settings screen with daily goal stepper](docs/screenshots/settings.png) |

## Features

- **Daily progress ring** — animated visual feedback of intake versus your goal.
- **Quick add** — log 125 ml, 250 ml, 333 ml, or 500 ml in a single tap, with a per-size counter.
- **Undo and reset** — remove the last drink or start the day over without leaving the home screen.
- **History** — every drink with its timestamp, plus a summary grouped by portion size and a total drink count.
- **Configurable goal** — set a daily target between 500 ml and 5,000 ml in 100 ml steps (default 2,500 ml).
- **Hydration reminders** — a local notification 90 minutes after the last logged drink.
- **Private by design** — no account, no network calls, no analytics. All data stays on the device.

## Architecture

Liquid Tracker is a small SwiftUI app that follows an MVVM-style split: views observe a
single `ObservableObject` that owns the state, persists it, and coordinates reminder
scheduling. There is no backend and no third-party dependency.

```mermaid
flowchart TD
    A[SwiftUI Views<br/>ContentView · HistoryView · SettingsView] -->|observe / mutate| B[LiquidData<br/>ObservableObject]
    B -->|encode & store| C[(UserDefaults)]
    B -->|schedule after each drink| D[ReminderManager<br/>singleton]
    D -->|UNUserNotificationCenter| E[iOS local notifications]
    A -.->|progress ring · counters| B
```

### Layers

| Layer | Type | Responsibility |
| --- | --- | --- |
| Presentation | `ContentView`, `ProgressCircle`, `QuickAddButton`, `HistoryView`, `SettingsView` | Render state, capture taps, animate the progress ring and counters. |
| State | `LiquidData` (`ObservableObject`) | Single source of truth for intake, goal, history, and per-size counts. Persists changes and schedules reminders. |
| Services | `ReminderManager` (singleton) | Requests notification permission and schedules a single pending hydration reminder. |
| Persistence | `UserDefaults` | Lightweight on-device storage for the current intake, daily goal, JSON-encoded history, and amount counts. |
| Platform | SwiftUI, UserNotifications | UI framework and local notification delivery. |

### Project structure

```text
LiquidTracker/
├── LiquidTracker/
│   ├── LiquidTrackerApp.swift        # @main entry point, notification permission on launch
│   ├── ContentView.swift             # Home screen, ProgressCircle, QuickAddButton
│   ├── Views/
│   │   ├── HistoryView.swift         # Drink log and summary
│   │   └── SettingsView.swift        # Daily goal configuration
│   ├── Models/
│   │   ├── LiquidData.swift          # Observable state, persistence, business logic
│   │   └── ReminderManager.swift     # Local notification scheduling
│   └── Assets.xcassets               # App icon and accent color
├── LiquidTrackerTests/               # Unit tests (Swift Testing)
└── LiquidTrackerUITests/             # UI tests (XCTest)
```

### Data model

| Key | Type | Persistence | Notes |
| --- | --- | --- | --- |
| `currentIntake` | `Double` | `UserDefaults` | Total millilitres logged today. |
| `dailyGoal` | `Double` | `UserDefaults` | Daily target, defaults to 2,500 ml. |
| `intakeHistory` | `[IntakeRecord]` | `UserDefaults` (JSON) | Ordered log of drinks, each with `id`, `amount`, and `timestamp`. |
| `amountCounts` | `[Double: Int]` | `UserDefaults` (string-keyed dictionary) | Number of drinks per portion size; drives the quick-add counters and summary. |

`quickAddAmounts` (`125`, `250`, `333`, `500` ml) is a constant in `LiquidData`.

### Core flows

- **Add a drink** — `addIntake(_:)` increases `currentIntake`, appends an `IntakeRecord`, and increments the matching amount count. Each mutation triggers persistence through `didSet` observers, and the new history entry schedules the next reminder 90 minutes out.
- **Undo** — `undoLastIntake()` removes the last record, subtracts its amount (clamped at zero), and decrements the count, deleting the key when it reaches zero.
- **Reset day** — `resetDaily()` clears the intake, history, and counts.
- **Progress** — `getProgress()` returns `min(currentIntake / dailyGoal, 1.0)`, which the ring animates.
- **Reminders** — on launch the app requests notification authorization. After each logged drink, `ReminderManager` replaces any pending request with one `hydrationReminder` scheduled 90 minutes later.

### Design decisions

- **One observable owner.** Views receive `LiquidData` via `@StateObject`/`@ObservedObject`; there is no global mutable state besides the notification service singleton.
- **Persistence inside the model.** `didSet` observers keep `UserDefaults` in sync, so views never deal with storage.
- **Offline-first and private.** The app performs no networking and collects no telemetry.
- **Small, framework-native surface.** Pure SwiftUI and UserNotifications, making the project easy to read, fork, and extend.

## Requirements

- macOS with Xcode 16 or newer
- iOS 18.1 or newer (iPhone and iPad)
- Swift 5

## Getting started

```bash
git clone https://github.com/bmerza/LiquidTracker.git
cd LiquidTracker
open LiquidTracker.xcodeproj
```

Select the `LiquidTracker` scheme and an iPhone simulator, then press **Run** (`⌘R`).
The app has no package dependencies or build scripts.

Run the test suites with **Test** (`⌘U`) or:

```bash
xcodebuild test \
  -project LiquidTracker.xcodeproj \
  -scheme LiquidTracker \
  -destination 'platform=iOS Simulator,name=iPhone 16'
```

## Testing

- `LiquidTrackerTests` — unit tests using Swift Testing (`import Testing`).
- `LiquidTrackerUITests` — UI tests using XCTest.

## License

Copyright (C) 2024 Bogdan Merza.

This program is free software: you can redistribute it and/or modify it under the
terms of the **GNU General Public License as published by the Free Software
Foundation, either version 3 of the License, or (at your option) any later version**.

This program is distributed in the hope that it will be useful, but **without any
warranty**; without even the implied warranty of merchantability or fitness for a
particular purpose. See the [GNU General Public License](LICENSE) for more details.
