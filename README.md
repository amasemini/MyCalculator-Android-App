# MyCalculator-Android-App
A clean, responsive, and offline native Android calculator application developed using **Kotlin** and **XML Layouts** in Android Studio. Designed for everyday arithmetic, budgeting, and quick calculations with real-time expression evaluation.

## Key Features
* **Real-Time Evaluation:** Displays both the typed mathematical expression (`tvExpression`) and the live calculated result (`tvResult`) simultaneously.
* **Operator Precedence (BODMAS):** Accurately evaluates complex expressions following standard mathematical order of operations.
* **Comprehensive Operations:** Supports basic arithmetic (`+`, `-`, `*`, `/`), percentages (`%`), decimals, positive/negative toggling (`+/-`), and continuous chain calculations.
* **Robust Error Handling:** Prevents application crashes using `try-catch` blocks and input validation, displaying clear feedback for division by zero and malformed expressions.
* **Interactive UI Feedback:** Features custom ripple effects and color state changes on button presses.

## Tech Stack & Requirements
* **Language:** Kotlin (100% Native)
* **UI Framework:** XML Layouts (`LinearLayout` & `GridLayout`)
* **IDE:** Android Studio
* **Minimum SDK:** API 24 (Android 7.0 Nougat)

## Project Structure
* `MainActivity.kt` – Core calculation logic, operator precedence handling, and button event listeners.
* `activity_main.xml` – Responsive two-zone user interface (Display zone and Keypad grid).
* `colors.xml` – Custom color palette and UI styling resources.

<img width="297" height="445" alt="Mobile App" src="https://github.com/user-attachments/assets/02425062-71b7-430c-97a8-dbfdc3cd893b" />

Full system design, architecture overview, and UI demonstration details are available in the attached project report (`MyCalculator_Project_Documentation.pdf`) in this repository.
