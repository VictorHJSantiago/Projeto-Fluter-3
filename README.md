<div align="center">

<img src="https://storage.googleapis.com/cms-storage-bucket/0dbfcc7a59cd1cf16282.png" alt="Flutter Logo" width="110" />

# 📱 Flutter 3 Project — Stateful Counter

**A foundational demo project exploring the core concepts of**
**`StatefulWidget` and state management with `setState()` in Flutter.**

<br>

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Material Design](https://img.shields.io/badge/Material%20Design-757575?style=for-the-badge&logo=materialdesign&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed_(Demo)-brightgreen?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)
![PRs](https://img.shields.io/badge/PRs-Welcome-ff69b4?style=for-the-badge)

<br>

### 🌐 Choose Language / Selecione o idioma / Elija el idioma

[![English](https://img.shields.io/badge/ENGLISH-CURRENT-blue?style=for-the-badge)](./README.md)
[![Português](https://img.shields.io/badge/PORTUGU%C3%8AS-README__PT.MD-green?style=for-the-badge)](./README_PT.md)
[![Español](https://img.shields.io/badge/ESPA%C3%91OL-README__ES.MD-yellow?style=for-the-badge)](./README_ES.md)

</div>

---

## 📖 About the Project

> This repository contains the **"Counter"** app — Flutter's default starter project, reimagined as a **foundational lesson** on the difference between Stateless and Stateful widgets.

The core goal is to demonstrate how the **UI (User Interface)** can react and rebuild dynamically in response to user interaction, by changing an internal piece of data — the application's **state**.

Simple in appearance, powerful in the concepts it teaches. Beyond the code itself, this README documents the project using a **lightweight software-engineering process** (requirements, use cases, traceability matrix, SRS and UML diagrams), so it can also serve as a teaching reference for software analysis & design.

---

<details>
<summary>📚 <b>Table of Contents</b> (click to expand)</summary>

- [✨ Core Concepts](#-core-concepts)
- [🛠️ Tech Stack](#️-tech-stack)
- [📋 1. Requirements](#-1-requirements)
  - [1.1 Functional Requirements (FR)](#11-functional-requirements-fr)
  - [1.2 Non-Functional Requirements (NFR)](#12-non-functional-requirements-nfr)
  - [1.3 Business Rules (BR)](#13-business-rules-br)
  - [1.4 Domain Requirements](#14-domain-requirements)
  - [1.5 Data Requirements](#15-data-requirements)
  - [1.6 Interface Requirements](#16-interface-requirements)
- [🎯 2. Use Cases](#-2-use-cases)
- [🔗 3. Requirements Traceability Matrix](#-3-requirements-traceability-matrix)
- [📄 4. Software Requirements Specification (SRS)](#-4-software-requirements-specification-srs)
- [🗺️ 5. UML & Structural Diagrams](#️-5-uml--structural-diagrams)
  - [5.1 Use Case Diagram](#51-use-case-diagram)
  - [5.2 Class Diagram](#52-class-diagram)
  - [5.3 Sequence Diagram](#53-sequence-diagram)
  - [5.4 Activity Diagram](#54-activity-diagram)
  - [5.5 State Machine Diagram](#55-state-machine-diagram)
  - [5.6 Component Diagram](#56-component-diagram)
- [🏗️ 6. Architecture Diagram & Flowchart](#️-6-architecture-diagram--flowchart)
- [🔑 The Heart of State — Code Deep Dive](#-the-heart-of-state--code-deep-dive)
- [🚀 Getting Started](#-getting-started)
- [📂 File Structure](#-file-structure)
- [🤝 Contributing](#-contributing)
- [👨‍💻 Author](#-author)
- [📄 License](#-license)

</details>

---

## ✨ Core Concepts

> This project demonstrates the pillars of Flutter's reactive architecture in a clear, progressive way.

| Concept | Class / Method | Description |
|:--------|:---------------:|:----------|
| 🧱 **StatelessWidget** | `MyApp` | An immutable widget — its properties don't change after creation. Ideal for the static structure of the app. |
| 🔄 **StatefulWidget** | `MyHomePage` | A widget that holds **mutable state** over time (e.g., the counter value). |
| 📦 **State Object** | `_MyHomePageState` | The object that stores the mutable information — the `_counter` variable. |
| ⚡ **setState()** | `setState()` | The vital function that **notifies Flutter** of state changes, triggering `build()` to redraw the UI. |
| 🌳 **Widget Tree** | `Scaffold → AppBar → Center → Column → Text` | The hierarchical structure that defines the screen's visual layout. |
| 👆 **Interactivity** | `onPressed` | Captures user events on the `FloatingActionButton` to trigger business logic. |

---

## 🛠️ Tech Stack

> Minimalist but foundational technologies — chosen to keep the focus entirely on state concepts.

| Technology | Role in the Project |
|:-----------|:------------------|
| **Flutter 3** | Google's UI toolkit for building natively-compiled, multi-platform apps (Android, iOS, Web, Desktop). |
| **Dart** | Modern programming language, optimized for reactive UI development. |
| **setState()** | Flutter's native method for managing **local widget state**. |
| **Material Design** | Visual component library: `Scaffold`, `AppBar`, `FloatingActionButton`. |
| **Flutter SDK** | Build tooling for Android, iOS, Web, Linux, macOS and Windows. |

---

## 📋 1. Requirements

<details>
<summary>▶ Click to expand <b>Requirements</b> (Functional, Non-Functional, Business Rules, Domain, Data, Interface)</summary>

### 1.1 Functional Requirements (FR)

| ID | Requirement | Priority |
|:---|:------------|:--------:|
| **FR01** | The system shall initialize and display a counter value starting at `0`. | High |
| **FR02** | The system shall increment the counter value by exactly `1` each time the user activates the increment control (FloatingActionButton). | High |
| **FR03** | The system shall display the current counter value in real time, centered on the main screen. | High |
| **FR04** | The system shall display a top app bar (`AppBar`) showing the application title. | Medium |
| **FR05** | The system shall provide a tooltip on the increment control describing its action. | Low |
| **FR06** | The system shall automatically rebuild and redraw the UI whenever the counter state changes. | High |

### 1.2 Non-Functional Requirements (NFR)

| ID | Category | Requirement |
|:---|:---------|:------------|
| **NFR01** | Portability | The application shall run on Android, iOS, Web, Windows, Linux and macOS from a single codebase. |
| **NFR02** | Usability | The UI shall follow Material Design guidelines for visual consistency. |
| **NFR03** | Performance | State updates shall be reflected on screen within a single frame (≈16ms / 60fps). |
| **NFR04** | Maintainability | The codebase shall use Dart null-safety and follow the lint rules defined in `analysis_options.yaml`. |
| **NFR05** | Compatibility | The application shall target Flutter SDK 3.x with a compatible Dart SDK. |

### 1.3 Business Rules (BR)

| ID | Rule |
|:---|:-----|
| **BR01** | The counter **always starts at `0`** when the application is launched. |
| **BR02** | The counter can **only be incremented**; there is no decrement or reset action in this version. |
| **BR03** | The counter has **no defined upper limit** other than the maximum value of Dart's `int` type. |
| **BR04** | The counter value is **volatile** — it is not persisted and resets to `0` whenever the application restarts. |

### 1.4 Domain Requirements

| ID | Requirement |
|:---|:------------|
| **DR01** | The core domain entity is the **Counter**, represented as an integer value (`_counter`) held by the `State` object. |
| **DR02** | The domain model follows Flutter's reactive **State pattern**: immutable configuration (`Widget`) + mutable data (`State`). |
| **DR03** | There are no external domain entities (users, sessions, persistence) — this is a single, self-contained interaction loop. |

### 1.5 Data Requirements

| ID | Requirement |
|:---|:------------|
| **DRQ01** | The only data item managed by the application is `_counter: int`. |
| **DRQ02** | Data lifecycle is scoped to the in-memory lifetime of the `_MyHomePageState` object; no database, file or network storage is used. |
| **DRQ03** | No data validation is required, since the counter is internally controlled and never receives external/typed input. |

### 1.6 Interface Requirements

| ID | Requirement |
|:---|:------------|
| **IR01** | The main screen shall contain an `AppBar` displaying the `title` property passed to `MyHomePage`. |
| **IR02** | The main screen shall contain a centered `Column` with two `Text` widgets: a static label and the dynamic counter value (style: `headlineMedium`). |
| **IR03** | The main screen shall contain a `FloatingActionButton` positioned per Material Design defaults, with an "add" icon and an "Increment" tooltip. |
| **IR04** | All interface text shall be provided via Dart string literals (no external i18n resource files in this version). |

</details>

---

## 🎯 2. Use Cases

<details>
<summary>▶ Click to expand <b>Use Cases</b></summary>

| ID | Name | Actor | Description |
|:---|:-----|:------|:------------|
| **UC01** | Launch Application | User | The user starts the app; the system initializes state and renders the initial UI with counter = 0. |
| **UC02** | Increment Counter | User | The user taps the floating action button to increase the counter by one. |

### UC01 — Launch Application

- **Actor:** User
- **Preconditions:** The app is installed/available on a supported platform.
- **Main flow:**
  1. The user opens the application.
  2. `main()` calls `runApp(MyApp())`.
  3. `MyApp` builds a `MaterialApp` containing `MyHomePage`.
  4. `createState()` initializes `_counter = 0`.
  5. `build()` renders the `Scaffold` with the counter at `0`.
- **Postconditions:** The UI displays `"0"`.

### UC02 — Increment Counter

- **Actor:** User
- **Preconditions:** The app is running and UC01 has completed.
- **Main flow:**
  1. The user taps the `FloatingActionButton`.
  2. `onPressed` triggers `_incrementCounter()`.
  3. `setState()` increments `_counter`.
  4. The framework calls `build()` again.
  5. The UI displays the new value.
- **Alternate flow:** None.
- **Postconditions:** The displayed counter equals the previous value + 1.

</details>

---

## 🔗 3. Requirements Traceability Matrix

<details>
<summary>▶ Click to expand <b>Traceability Matrix</b></summary>

| Requirement | Description | Use Case | Related Diagram(s) | Verification Method |
|:------------|:-------------|:--------:|:--------------------|:---------------------|
| FR01 | Initial counter = 0 | UC01 | Sequence, State Machine | Widget test |
| FR02 | Increment on tap | UC02 | Sequence, Activity, Class | Widget test (`widget_test.dart`) |
| FR03 | Display counter value | UC01, UC02 | Component, Class | Visual inspection / widget test |
| FR04 | AppBar with title | UC01 | Component | Visual inspection |
| FR05 | Tooltip on FAB | UC02 | Component | Visual inspection |
| FR06 | UI rebuild on state change | UC02 | Sequence, State Machine, Activity | Widget test |
| NFR01 | Multi-platform support | UC01 | Component, Architecture | Manual build per platform |
| NFR02 | Material Design compliance | UC01, UC02 | Component | Visual inspection |
| NFR03 | 60fps state update | UC02 | Sequence | Performance profiling |
| BR01 | Counter starts at 0 | UC01 | State Machine | Widget test |
| BR02 | Counter only increments | UC02 | Activity | Code review |

</details>

---

## 📄 4. Software Requirements Specification (SRS)

<details>
<summary>▶ Click to expand <b>SRS Summary</b> (IEEE 830-style)</summary>

### 4.1 Introduction

- **Purpose:** Define the functional and non-functional behavior of the Stateful Counter demo app.
- **Scope:** A single-screen Flutter application demonstrating `StatefulWidget` and `setState()`.
- **Definitions:** *FR* = Functional Requirement, *NFR* = Non-Functional Requirement, *BR* = Business Rule, *FAB* = Floating Action Button.
- **References:** [Flutter documentation](https://docs.flutter.dev), [Material Design guidelines](https://m3.material.io).

### 4.2 Overall Description

- **Product perspective:** Standalone educational app, no external systems or APIs.
- **Product functions:** Display and increment an in-memory integer counter (see [§1.1](#11-functional-requirements-fr)).
- **User characteristics:** End users / students learning Flutter state management — no special technical knowledge required to operate the app.
- **Constraints:** Must run on the platforms listed in [§1.2 NFR01](#12-non-functional-requirements-nfr); built with Flutter 3.x / Dart.
- **Assumptions & dependencies:** Depends only on the Flutter SDK; no third-party packages required (`pubspec.yaml` has no external dependencies).

### 4.3 Specific Requirements

All specific requirements are detailed in [Section 1 — Requirements](#-1-requirements) (Functional, Non-Functional, Business Rules, Domain, Data and Interface).

### 4.4 Verification

Behavioral requirements are verified through the widget test located at `test/widget_test.dart`, which asserts that the counter starts at `0` and increments to `1` after a tap on the `FloatingActionButton`.

</details>

---

## 🗺️ 5. UML & Structural Diagrams

<details>
<summary>▶ Click to expand <b>UML & Structural Diagrams</b> (rendered with Mermaid)</summary>

### 5.1 Use Case Diagram

```mermaid
graph LR
    User((👤 User))
    subgraph "Counter App"
        UC1([Launch Application])
        UC2([Increment Counter])
    end
    User --> UC1
    User --> UC2
    UC2 -. extends .-> UC1
```

### 5.2 Class Diagram

```mermaid
classDiagram
    class StatelessWidget
    class StatefulWidget
    class State~T~

    class MyApp {
        +build(BuildContext) Widget
    }
    class MyHomePage {
        +String title
        +createState() State
    }
    class _MyHomePageState {
        -int _counter
        +_incrementCounter() void
        +build(BuildContext) Widget
    }

    StatelessWidget <|-- MyApp
    StatefulWidget <|-- MyHomePage
    State <|-- _MyHomePageState
    MyHomePage --> _MyHomePageState : creates
    MyApp --> MyHomePage : contains
```

### 5.3 Sequence Diagram

```mermaid
sequenceDiagram
    actor User
    participant FAB as FloatingActionButton
    participant State as _MyHomePageState
    participant Flutter as Flutter Framework

    User->>FAB: onPressed (tap)
    FAB->>State: _incrementCounter()
    State->>State: setState(() => _counter++)
    State->>Flutter: markNeedsBuild()
    Flutter->>State: build(context)
    State-->>Flutter: updated widget tree
    Flutter-->>User: render updated UI
```

### 5.4 Activity Diagram

```mermaid
flowchart TD
    A([Start]) --> B[App launches, _counter = 0]
    B --> C[Display Scaffold with counter]
    C --> D{User taps FAB?}
    D -- Yes --> E[_incrementCounter executes]
    E --> F[setState updates _counter]
    F --> G[build rebuilds widget tree]
    G --> C
    D -- No --> C
```

### 5.5 State Machine Diagram

```mermaid
stateDiagram-v2
    [*] --> Created : createState()
    Created --> Idle : initState()
    Idle --> Updating : _incrementCounter()
    Updating --> Idle : setState() completes / build()
    Idle --> Disposed : dispose()
    Disposed --> [*]
```

### 5.6 Component Diagram

```mermaid
graph TD
    main[main.dart] --> MyApp
    MyApp --> MaterialApp
    MaterialApp --> MyHomePage
    MyHomePage --> Scaffold
    Scaffold --> AppBar
    Scaffold --> Center
    Center --> Column
    Column --> Text1["Text: static label"]
    Column --> Text2["Text: counter value"]
    Scaffold --> FAB[FloatingActionButton]
```

</details>

---

## 🏗️ 6. Architecture Diagram & Flowchart

<details>
<summary>▶ Click to expand <b>Architecture Diagram & Flowchart</b></summary>

### 6.1 Architecture Overview

The app follows a lightweight **reactive "View + State" architecture** — a simplified analogue of MVC, where the `State` object plays the role of both *Controller* (event handling) and *Model* (data holder).

```mermaid
graph TD
    subgraph View
        Build["build() — Widget tree"]
    end
    subgraph "State / Controller"
        StateObj[_MyHomePageState]
        Handler[_incrementCounter]
    end
    subgraph Model
        Counter["_counter : int"]
    end

    User((User)) -->|tap| Handler
    Handler --> Counter
    Handler --> StateObj
    StateObj -->|setState| Build
    Counter --> Build
    Build -->|renders| User
```

### 6.2 Application Flowchart

```mermaid
flowchart TD
    Start([main]) --> Run["runApp(MyApp())"]
    Run --> Build1["MyApp.build → MaterialApp"]
    Build1 --> Home[MyHomePage]
    Home --> CreateState["createState() → _MyHomePageState"]
    CreateState --> BuildUI["build() → Scaffold UI"]
    BuildUI --> Wait{Wait for interaction}
    Wait -->|FAB tap| Increment[_incrementCounter]
    Increment --> SetState[setState]
    SetState --> BuildUI
    Wait -->|App closed| End([End])
```

</details>

---

## 🔑 The Heart of State — Code Deep Dive

> All interactive logic lives in `lib/main.dart`. The data flow is simple, direct and powerful.

```dart
// 1. The StatefulWidget declares that it holds mutable state
class MyHomePage extends StatefulWidget {
  const MyHomePage({super.key, required this.title});
  final String title;

  @override
  State<MyHomePage> createState() => _MyHomePageState();
}

// 2. The State Object stores and manages the mutable data
class _MyHomePageState extends State<MyHomePage> {
  int _counter = 0; // ← THE STATE: the data that can change

  void _incrementCounter() {
    setState(() {
      // 3. setState() notifies Flutter and triggers a UI rebuild
      _counter++;
    });
  }

  @override
  Widget build(BuildContext context) {
    // 4. build() is called again, displaying the new _counter value
    return Scaffold(
      appBar: AppBar(title: Text(widget.title)),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: <Widget>[
            const Text('You have pushed the button this many times:'),
            Text(
              '$_counter', // ← the state is reflected here
              style: Theme.of(context).textTheme.headlineMedium,
            ),
          ],
        ),
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: _incrementCounter, // ← user event
        tooltip: 'Increment',
        child: const Icon(Icons.add),
      ),
    );
  }
}
```

**Summarized flow:**

```
👆 User presses the button
        ↓
⚡ _incrementCounter() is called
        ↓
📦 setState() increments _counter
        ↓
🔄 Flutter calls build() again
        ↓
🖥️ UI is redrawn with the new value
```

---

## 🚀 Getting Started

### 📋 Prerequisites

| Requirement | Detail |
|:------------|:--------|
| **Flutter SDK** | Version **3.x.x or higher**, installed and configured in your `PATH`. |
| **Code Editor** | **VS Code** (with the Flutter extension) or **Android Studio** recommended. |
| **Device/Emulator** | Android, iOS, Chrome (web) or Desktop, configured and running. |

---

### 🔧 Step by Step

**1. Clone the repository:**

```bash
git clone https://github.com/VictorHJesusSantiago/projeto-flutter-1.git
cd projeto-flutter-1
```

**2. Install dependencies:**

```bash
# This project has no external dependencies,
# but this is Flutter's standard command:
flutter pub get
```

**3. Check your Flutter environment:**

```bash
flutter doctor
```

**4. Run the application:**

```bash
# On the default device (emulator or physical)
flutter run

# Specifically on Chrome (Web)
flutter run -d chrome

# List all available devices
flutter devices
```

---

### 🛰️ Supported Platforms

| Platform | Command | Status |
|:---------|:--------|:------:|
| 🤖 **Android** | `flutter run -d android` | ✅ Supported |
| 🍎 **iOS** | `flutter run -d ios` | ✅ Supported |
| 🌐 **Web (Chrome)** | `flutter run -d chrome` | ✅ Supported |
| 🪟 **Windows** | `flutter run -d windows` | ✅ Supported |
| 🐧 **Linux** | `flutter run -d linux` | ✅ Supported |
| 🍏 **macOS** | `flutter run -d macos` | ✅ Supported |

---

## 📂 File Structure

```plaintext
projeto-flutter-1/
│
├── 📁 android/                    # ⚙️  Android config and native code
├── 📁 ios/                        # ⚙️  iOS config and native code
├── 📁 linux/                      # ⚙️  Linux native config
├── 📁 macos/                      # ⚙️  macOS native config
├── 📁 windows/                    # ⚙️  Windows native config
├── 📁 web/                        # ⚙️  Web native config
│
├── 📁 lib/
│   └── 📄 main.dart               # ✨ ENTRY POINT — all app logic
│
├── 📁 test/
│   └── 📄 widget_test.dart        # 🧪 Default Flutter widget test
│
├── 📄 pubspec.yaml                # 📦 Project metadata, dependencies and assets
├── 📄 analysis_options.yaml       # 🔍 Dart linter rules
└── 📄 .gitignore                  # 🚫 Files ignored by Git
```

---

## 🤝 Contributing

> Contributions make the open-source community an amazing place to learn and grow. Any improvement is greatly appreciated!

| Step | Action | Command |
|:----:|:-------|:--------|
| 1️⃣ | **Fork** | Fork the repository to your own account. |
| 2️⃣ | **Branch** | Create your feature branch. | `git checkout -b feature/NewFeature` |
| 3️⃣ | **Commit** | Save your changes with a clear message. | `git commit -m 'feat: Add NewFeature'` |
| 4️⃣ | **Push** | Push the branch to the remote repository. | `git push origin feature/NewFeature` |
| 5️⃣ | **Pull Request** | Open a PR detailing the changes made. | — |

<div align="center">

<br>

**If this project was helpful to your studies, leave a ⭐️ on the repository!**

</div>

---

## 👨‍💻 Author

<div align="center">

<br>

**Victor H. J. Santiago**

<br>

[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/VictorHJesusSantiago)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/victor-henrique-de-jesus-santiago/)

</div>

---

## 📄 License

<div align="center">

This project is distributed under the **MIT License**.
See the [`LICENSE`](./LICENSE) file in the repository for more information.

![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

</div>

---

<div align="center">

*Made with 💙 and Flutter by **Victor H. J. Santiago***

</div>
