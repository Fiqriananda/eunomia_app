# Eunomia Mobile

Flutter mobile client for the Eunomia project management & issue tracking platform.

## Team Members

- 103022430003 — Muhammad Fiqri Ananda Hakin
- 103022400094 — Nafis Rayyan
- 103022400013 — Muhammad Ezra Firsyabani N.
- 103022400100 — Tiansen Tallane
- 103022400142 — Muhammad Nabil Gitaro

## Tech Stack

- Flutter
- GetX
- Firebase Cloud Messaging
- REST API

## Features

- Authentication (Sign In and Register)
- Dashboard Overview and Workspace Switcher
- Tasks and Issues (List View and Kanban Board)
- Task Detail with Subtasks, Comments, Mentions, and Reactions
- Inbox Notifications with Firebase Cloud Messaging
- Cycles (Sprints, Workspace Members, and Trash)
- Profile Settings with WhatsApp Reminders
- Admin Performance Indicators

## Getting Started

1. Install dependencies: `flutter pub get`
2. Run the app: `flutter run`
3. Build release APK: `flutter build apk --release`

## Project Structure

- `lib/app/core` — theme tokens and SVG icons
- `lib/app/data` — data models, API client, and notification service
- `lib/app/modules` — GetX feature modules (bindings, controllers, views)
- `lib/app/routes` — named routes and page bindings
- `lib/app/widgets` — shared UI components and bottom sheets
