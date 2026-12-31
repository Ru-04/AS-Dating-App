# AS Dating App

## Overview

An Expo (React Native) project intended to become a dating app. At present it is the default Expo Router template with its Welcome and Explore tabs. No dating features (accounts, profiles, matching, chat) are implemented.

## Technology stack

- Expo SDK 54 and Expo Router
- React Native 0.81, React 19
- TypeScript

## Project structure

```text
app/              screens: (tabs)/index, (tabs)/explore, modal
components/       template UI components
constants/        theme
hooks/            colour scheme hooks
assets/           images
scripts/          reset-project.js (from the template)
```

## Installation

Needs Node.js 20.19 or later.

```bash
git clone https://github.com/Ru-04/AS-Dating-App.git
cd AS-Dating-App
npm install
```

## Running

```bash
npx expo start
```

Scan the QR code with Expo Go, or press `a` (Android), `i` (iOS) or `w` (web).

`npm run reset-project` swaps the template screens for a blank starting point.

## Testing

There are no tests. `npx tsc --noEmit` passes and an Android bundle exports, which only shows that the starting point is sound.

## Limitations and next steps

The next step is to replace the template screens with the first real features. The repository does not yet contain a feature plan or design.

## Author

GitHub: https://github.com/Ru-04
