# MyFirstApp

Developed by Dr. Zeeshan Bhatti

## Overview
`MyFirstApp` (package: `com.bsit.myfirstapp`) is an introductory Android Studio Java example featuring a `ConstraintLayout` with greeting `TextView` elements (`"Hello World!"`, `"HEllo BSIT Morning"`) and a `Button`.

## Learning Objectives
- Creating a first Android Studio Java project.
- Placing `TextView` and `Button` components inside a `ConstraintLayout`.
- Configuring Edge-to-Edge window insets.

## Technologies Used
- **Language:** Java (Java 11)
- **UI & Layouts:** XML, `ConstraintLayout`, `TextView`, `Button`
- **AndroidX Libraries:** `appcompat` (1.7.1), `activity` (1.10.1), `constraintlayout` (2.2.1)
- **Design:** Material Components (`com.google.android.material:material` 1.12.0)
- **Build System:** Gradle 8.13 (Kotlin DSL) with Android Gradle Plugin 8.11.1
- **Testing Dependencies:** JUnit 4, AndroidX JUnit, Espresso

## Project Features
- Displays `"Hello World!"`, `"HEllo BSIT Morning"`, and a `Button` in `activity_main.xml`.
- `MainActivity.java` initializes Edge-to-Edge display (no button listener wired yet).

## Project Structure
```text
MyFirstApp/
├── app/
│   ├── build.gradle.kts
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/bsit/myfirstapp/MainActivity.java
│       └── res/layout/activity_main.xml
├── gradle/
│   ├── libs.versions.toml
│   └── wrapper/
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
├── gradlew
└── gradlew.bat
```

## Requirements
- **Android Studio:** Compatible with AGP 8.11.1 (exact version Not specified in project files)
- **JDK:** Java 11
- **Gradle:** 8.13 (configured via Gradle Wrapper)
- **Android SDK:** `minSdk 24`, `compileSdk 36`, `targetSdk 36`

## How to Run
1. Clone or download this repository.
2. Open **Android Studio** and select **Open**.
3. Choose the `MyFirstApp` folder.
4. Wait for Gradle Sync to finish and run on an emulator or device (API 24+).

## Educational Purpose
This project is an introductory educational example for BSIT Android application development classes.

## Author
Dr. Zeeshan Bhatti

GitHub:
https://github.com/DrZeeshanBhatti
