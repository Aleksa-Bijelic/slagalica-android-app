# Puzzle Game (Slagalica) - Android Application

A collaborative Android project developed by a team of three. The application is a puzzle game inspired by RTS content, currently in active development.

---

## About the Project

Native Android puzzle game built with Kotlin. The game supports both **single-player** and **local two-player mode** (on two separate phones).

Users can register, log in, play the puzzle game, view notifications, and track their statistics.

---

## Features

- User registration with email confirmation
- Login system (email/username + password)
- Guest mode
- Single-player puzzle game
- Local two-player mode (on two phones)
- Notifications section
- User profile with statistics
- Logout functionality

---

## Project Setup

### Requirements
- Android Studio
- Android device or emulator (API level 30+, Android 11+)

### Firebase Configuration
1. Copy `google-services.json.example` → `google-services.json`
2. Replace `"ENTER_VAULE-HERE"` with your valid Firebase API key
3. Place the file in the `app/` directory

---

## Application Flow

- On launch, users can **Register**, **Log In**, or **Continue as Guest**.
- Registration sends a confirmation email.
- Main screen provides access to the puzzle game (Single Player & Two Player).
- Bottom navigation:
  - Game
  - Notifications
  - Profile
- Logout returns user to the authentication screen.

---

## Tech Stack

- Kotlin
- Android Jetpack (ViewModel, Navigation, etc.)
- Firebase Authentication
- Material Design 3

---

## Team

Developed by a team of three.

---

## Status

**In Development**

---

### Notes
- Two-player mode works locally on two separate Android devices.
- More features and improvements are planned.

---

**Ready to copy!** 

Ako hoćeš još neke izmene (npr. da naglasimo two-player više, ili da dodamo nešto drugo) — samo kaži.
