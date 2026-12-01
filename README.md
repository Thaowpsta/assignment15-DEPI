# Assignment 15 - DEPI (Digital Egypt Pioneers Initiative)

A Flutter mobile application developed as part of the Digital Egypt Pioneers Initiative (DEPI) training program (Assignment 15).

---

## 📱 Project Overview

This project showcases core Flutter UI development concepts, focusing on layout building, scrollable lists, custom containers, and precise widget positioning using `Stack` and `Align`. 

### Key Features
- **Custom AppBar**: Features a leading menu icon, title (`Assignment1`), and a search action icon.
- **Scrollable ListView (`ListView.builder`)**: Efficiently renders a list of 10 customized card items.
- **Dynamic Color Shades**: Utilizes varying shades of deep purple (`Colors.deepPurple`) across list items for a clean aesthetic.
- **Stacked Layout & Alignment**: Each list item utilizes a `Stack` combined with `Align` widgets to position text elements precisely at the **Top Left**, **Center**, and **Bottom Right**.

---

## 🛠️ Tech Stack

- **Framework**: [Flutter](https://flutter.dev) (SDK `>=3.4.3 <4.0.0`)
- **Language**: [Dart](https://dart.dev)
- **UI Components**: Material Design

---

## 📂 Project Structure

```text
assignment15-DEPI/
├── android/            # Android platform-specific files
├── ios/                # iOS platform-specific files
├── lib/
│   └── main.dart       # Main entry point and UI widget tree (MyApp, MyListView)
├── test/
│   └── widget_test.dart# Widget testing suite
├── pubspec.yaml        # Project dependencies and asset configuration
└── README.md           # Project documentation
```

---

## 🚀 Getting Started

Follow these steps to run the project locally on your machine or emulator.

### Prerequisites
- Ensure you have the [Flutter SDK](https://docs.flutter.dev/get-started/install) installed.
- An active Android emulator, iOS simulator, or physical device connected.

### Installation & Execution

1. **Clone the repository** (or navigate to your project directory):
   ```bash
   cd assignment15-DEPI
   ```

2. **Install dependencies**:
   ```bash
   flutter pub get
   ```

3. **Run the application**:
   ```bash
   flutter run
   ```

---

## 👨‍💻 Author

Developed for **DEPI (Digital Egypt Pioneers Initiative)**.
