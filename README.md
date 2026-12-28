# CampusConnect

A cross-platform mobile app that helps students connect on campus — discover events, join study groups, find places on a map, and keep a student profile, all backed by Firebase.

Built with **React Native, Expo, and TypeScript** for iOS and Android from a single codebase.

## Features

- **Authentication** — sign up and log in with Firebase Authentication, with auth state managed through React Context (`context/AuthContext.tsx`)
- **Student profiles** — Firestore-backed profiles stored in the `students` collection
- **Events** — browse campus events and activities, with comments on activities (`activities` collection and subcollections)
- **Study groups** — discover and join groups from the Groups tab
- **Campus map** — location-aware map view using `expo-location` and `react-native-maps`
- **Tab navigation** — Home, Events, Groups, Map, and Profile tabs built with Expo Router file-based routing

## Tech Stack

| Area | Tools |
| --- | --- |
| Framework | React Native 0.81, Expo SDK 54, React 19 |
| Language | TypeScript |
| Routing | Expo Router (file-based) |
| Backend | Firebase Authentication, Cloud Firestore |
| Maps & location | react-native-maps, expo-location |
| State | React Context API |
| Tooling | ESLint (eslint-config-expo) |

## Project Structure

```
app/
  (auth)/        Login and sign-up screens
  (tabs)/        Home, Events, Groups, Map, Profile
components/      Reusable UI (ActivityCard, NewsFeed)
context/         AuthContext for session state
services/        Firebase config and data services
                 (auth, students, events, activities)
types/           Shared TypeScript types
```

## Getting Started

### Prerequisites

- Node.js 18+
- Expo Go app on your phone, or an iOS/Android emulator
- A Firebase project with Authentication (Email/Password) and Cloud Firestore enabled

### Setup

1. Clone the repository and install dependencies:

   ```bash
   git clone https://github.com/Princewillie0000/CampusConnect.git
   cd CampusConnect
   npm install
   ```

2. Add your Firebase configuration in `services/firebaseConfig.ts`.

3. Start the development server:

   ```bash
   npx expo start
   ```

4. Scan the QR code with Expo Go, or press `i` / `a` for the iOS simulator / Android emulator.

## Author

**Princewill Ndubuisi Ugochukwu** — Software Engineer (Mobile & Full-Stack), Toronto, Canada

- GitHub: [@Princewillie0000](https://github.com/Princewillie0000)
- LinkedIn: [prince-ndubuisi-8014773a2](https://www.linkedin.com/in/prince-ndubuisi-8014773a2/)
- Portfolio: [my-portfolio-livid-two-67.vercel.app](https://my-portfolio-livid-two-67.vercel.app/)
