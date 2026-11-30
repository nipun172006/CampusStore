# CampusStore Mobile

CampusStore is a beginner-friendly React Native app for browsing everyday campus essentials. Assignment 1 builds only the static Home screen foundation using the concepts covered in Class 1.

## Assignment 1 features

- CampusStore app name and tagline
- Campus location displayed in a Flexbox row
- Static search `TextInput` with an informative placeholder
- Scrollable "Shop by Category" introduction
- Safe-area support for phone screens
- Styles created with `StyleSheet.create`

This milestone does not contain category cards, search logic, navigation, authentication, a backend, a cart or checkout.

## Technologies

- React Native
- Expo SDK 58
- Expo Router
- TypeScript

## Project structure

```text
campusstore-mobile/
├── src/
│   └── app/
│       ├── _layout.tsx
│       └── index.tsx
├── app.json
├── package.json
└── tsconfig.json
```

## Run the project

```bash
npm install
npx expo start
```

Scan the QR code with Expo Go, or press `i` for the iOS Simulator.

## Assignment 1 test checklist

- The app opens without crashing.
- The header shows the app identity, tagline and campus location.
- The search input is visible and accepts typing.
- The category heading and introductory text are visible.
- Content remains readable and scrollable on a small phone.
- All visible text is inside React Native `Text` components.

## Submission

- Git tag: `assignment-1`
- Add two screenshots and a 30–60 second demo before submitting.
