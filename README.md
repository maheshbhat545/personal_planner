# Personal Planner

A calm, single-file personal planner for your days, weeks, habits, money, trips, and ideas—synced privately across devices with Google Sign-In and Firebase Firestore.

**Live App:** [https://maheshbhat545.github.io/personal_planner/](https://maheshbhat545.github.io/personal_planner/)

## Features

- **Today:** Top 3 priorities, a shared weekly To-Do list, time blocks, daily notes, and an upcoming events countdown.
- **Week & Month:** Clean Mon–Sun weekly overview and monthly calendar with quick day navigation.
- **Goals & Year:** Visual Dream Board with progress tracking and next steps.
- **Habits:** Weekly habit tracker with streaks, a monthly habit ring/grid, XP & ranks, and a yearly activity heatmap.
- **Money:** Income, expenses, balance, and spending breakdown by category (`₹`, `$`, `€`, `£`).
- **Trips:** Destination cards, itineraries, stopovers, and packing checklists.
- **Brain Dump:** Capture quick thoughts with color coding and move them straight into a weekly To-Do list.
- **Backups:** One-click JSON **Export** and **Import** anytime.

## Cloud Sync & Privacy

- Powered by **Firebase Authentication (Google Sign-In)** and **Cloud Firestore**.
- When signed out, data is saved locally in your browser's `localStorage`.
- When signed in with Google, your planner syncs in real time across devices under your own private path: `users/{userId}/planner/main`.
- Firestore security rules restrict read/write access strictly to the signed-in user (`request.auth.uid == userId`), so each Google account has its own completely isolated planner.

## Tech Stack

- Single-file HTML (`index.html`)
- Tailwind CSS (via CDN)
- Vanilla JavaScript
- Firebase Web SDK (Auth + Firestore)
- Hosted on GitHub Pages
