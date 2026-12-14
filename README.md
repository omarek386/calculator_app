<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:21384A,50:396685,100:79ADAD&height=220&section=header&text=Calculator%20App&fontSize=52&fontColor=FFFFFF&fontAlignY=38&desc=Flutter%20Integer%20Calculator%20with%20Dark%20UI%20%26%20Material%203&descSize=17&descAlignY=58&animation=fadeIn" width="100%" alt="Calculator App Banner" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-SDK-21384A?style=for-the-badge&logo=flutter&logoColor=79ADAD" alt="Flutter" />
  <img src="https://img.shields.io/badge/Dart-%5E3.5.4-396685?style=for-the-badge&logo=dart&logoColor=FFFFFF" alt="Dart ^3.5.4" />
  <img src="https://img.shields.io/badge/Material%203-Enabled-21384A?style=for-the-badge&logo=materialdesign&logoColor=79ADAD" alt="Material 3" />
  <img src="https://img.shields.io/badge/flutter__lints-%5E4.0.0-396685?style=for-the-badge&labelColor=21384A&color=396685" alt="flutter_lints ^4.0.0" />
  <img src="https://img.shields.io/badge/Platforms-Android%20%7C%20iOS%20%7C%20Web%20%7C%20Desktop-79ADAD?style=for-the-badge&labelColor=21384A&color=396685" alt="Platforms" />
</p>

---

## Overview

**Calculator App** is a lightweight integer calculator built with **Flutter** and **Material 3** (`v1.0.0+1`). It features a high-contrast dark interface (`#000000` background with `#409644` accents), dual stepper controls for adjusting two integer operands, six binary operation buttons, a live equation display box, and a one-tap reset control.

State is managed locally inside `HomeScreen` using Flutter's built-in `StatefulWidget` (`setState`), with zero third-party runtime packages beyond `cupertino_icons`.

---

## Screenshots

<p align="center">
  <img src="https://github.com/user-attachments/assets/ee3a361d-311f-454b-bc97-9504378ab0f6" alt="Calculator App Screenshot" width="300" />
</p>

---

## Features

- **Live Equation & Result Box** — Displays `[First Number] [Operator] [Second Number] = [Result]` inside a bordered display container with dedicated rounded number cards and dynamic operator symbols (`+`, `-`, `x`, `÷`, `^`, `%`).
- **Dual Integer Stepper Controls** — Independent `+` and `-` outlined icon buttons to increment or decrement **The first Number** and **The second Number** (supports positive, zero, and negative integers).
- **Six Operation Actions** — Arranged in a 3×2 button layout:

| Button Label | Symbol | Implemented Expression | Behavior |
| :--- | :---: | :--- | :--- |
| `+ Addition` | `+` | `number1 + number2` | Integer addition |
| `- Subtraction` | `-` | `number1 - number2` | Integer subtraction |
| `x Multiplication` | `x` | `number1 * number2` | Integer multiplication |
| `÷ Division` | `÷` | `number1 ~/ number2` | Truncating integer division |
| `^ Exponentiation` | `^` | `number1 ^ number2` | Labeled Exponentiation in UI (evaluates Dart's bitwise XOR `^` operator) |
| `% Modulus` | `%` | `number1 % number2` | Integer remainder (modulo) |

- **One-Tap Reset (`Reset All`)** — Circular `CircleAvatar` button that resets both operands and the result to `0` and clears the active operator.
- **Cross-Platform Project Setup** — Includes standard Flutter target configurations for Android, iOS, Web, Linux, macOS, and Windows.

---

## Tech Stack

| Layer | Technology | Details |
| :--- | :--- | :--- |
| **Framework** | Flutter | `uses-material-design: true`, `useMaterial3: true` |
| **Language** | Dart | SDK constraint `^3.5.4` (`pubspec.yaml`) |
| **UI & Icons** | Material 3 & `cupertino_icons` | `cupertino_icons: ^1.0.8` + Material Icons |
| **State Management** | Built-in `StatefulWidget` | Local state via `setState` in `HomeScreen` |
| **Linting** | `flutter_lints` | `^4.0.0` via `analysis_options.yaml` |
| **Testing** | `flutter_test` | Flutter SDK test framework |
| **Target Platforms** | Multi-platform | Android, iOS, Web, Linux, macOS, Windows |

---

## Project Structure

```text
calculator_app/
├── lib/
│   ├── constants/
│   │   ├── colors.dart                  # Primary accent color (MysColors.primary = #409644)
│   │   ├── images.dart                  # Remote GIF URL used for the Reset button background
│   │   └── strings.dart                 # App title and button label constants
│   ├── presentation/
│   │   ├── screens/
│   │   │   └── home_screen.dart         # Main calculator screen, state, steppers, operations, reset
│   │   └── widgets/
│   │       └── result_box.dart          # Equation display box, number cards, operator & equals icons
│   ├── main.dart                        # Application entry point & MaterialApp configuration
│   └── test.dart                        # Empty placeholder file
├── test/
│   └── widget_test.dart                 # Default Flutter widget test template
├── android/                             # Android platform configuration
├── ios/                                 # iOS platform configuration
├── web/                                 # Web platform configuration
├── linux/                               # Linux desktop configuration
├── macos/                               # macOS desktop configuration
├── windows/                             # Windows desktop configuration
├── analysis_options.yaml                # Dart analyzer & flutter_lints configuration
└── pubspec.yaml                         # Project metadata, SDK constraints, and dependencies
```

---

## Getting Started

### Prerequisites

- **Flutter SDK** (supporting Dart SDK `^3.5.4`) — verify your installation with `flutter doctor`
- A connected mobile device, emulator/simulator, Chrome (for Web), or desktop toolchain for your target platform

### Installation & Run

1. **Clone the repository**

   ```bash
   git clone https://github.com/omarek386/calculator_app.git
   cd calculator_app
   ```

2. **Install dependencies**

   ```bash
   flutter pub get
   ```

3. **Run the application**

   ```bash
   flutter run
   ```

   To target a specific platform or device:

   ```bash
   flutter devices
   flutter run -d <device_id>
   ```

4. **Run static analysis**

   ```bash
   flutter analyze
   ```

> **Note:** The `Reset All` circular button loads its background image from a remote URL defined in `lib/constants/images.dart` via `NetworkImage`, so an active internet connection is required for that graphic to display. Also note that dividing or taking the modulus with `The second Number` set to `0` is not currently guarded against division by zero.

---

## Author

<div align="center">

### **Omar Khalifa**
**Mobile & Full-Stack Developer** · Alexandria, Egypt

<p align="center">
  <a href="https://omarkhalifa.me">
    <img src="https://img.shields.io/badge/Portfolio-omarkhalifa.me-21384A?style=for-the-badge&logo=googlechrome&logoColor=79ADAD" alt="Portfolio" />
  </a>
  <a href="https://linkedin.omarkhalifa.me">
    <img src="https://img.shields.io/badge/LinkedIn-Omar%20Khalifa-396685?style=for-the-badge&logo=linkedin&logoColor=FFFFFF" alt="LinkedIn" />
  </a>
  <a href="mailto:omar@omarkhalifa.me">
    <img src="https://img.shields.io/badge/Email-omar%40omarkhalifa.me-21384A?style=for-the-badge&logo=gmail&logoColor=79ADAD" alt="Email" />
  </a>
</p>

</div>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:79ADAD,50:396685,100:21384A&height=120&section=footer" width="100%" alt="Footer Wave" />
</p>
