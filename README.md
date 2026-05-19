# Puzzle Game (Slagalica) - Android Application

A collaborative Android project developed by a team of three. The application is a puzzle game inspired by RTS content, currently in active development.

---

## About the Project

This is a native Android application built with **Android Studio** (Kotlin). The main focus is a **puzzle game** based on RTS material. 

The app allows users to:
- Register and log in with email verification
- Play the puzzle game in single-player mode
- View notifications
- Track personal statistics and profile data

---

## Features

- User registration with email confirmation
- Login system (email/username + password)
- Guest mode support
- Puzzle game (single player)
- Notifications section
- User profile with statistics
- Logout functionality

---

## Project Setup

### Requirements
- Android Studio
- Android device or emulator (API level 30+, Android 11+)

### Firebase Configuration
1. Copy `google-services.json.example` to `google-services.json`
2. Replace `"ENTER_VAULE-HERE"` with your valid Firebase project API key
3. Place the file in the `app/` directory

---

## Application Flow

- When the app launches, users can **Register**, **Log In**, or **Continue as Guest**.
- Registration sends a confirmation email for account verification.
- Main screen provides access to the puzzle game.
- Bottom navigation includes:
  - **Game** – Start the puzzle
  - **Notifications** – View all notifications
  - **Profile** – User info and statistics
- Logout button returns the user to the authentication screen.

---

## Tech Stack

- Kotlin
- Android Jetpack (ViewModel, LiveData, Navigation, etc.)
- Firebase Authentication + Firestore / Realtime Database
- Material Design 3

---

## Team

Developed in a team of three.

---

## Status

**In Development** – Core features are being implemented.

---

### Notes
- The game is currently single-player only.
- More game modes and features will be added in future updates.

---

**Feel free to contribute or report issues!**
