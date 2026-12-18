# 0001. Mobile app: React with Capacitor and SQLite

- Status: accepted
- Date: 2026-12-18

## Context

The app must run on Android first and also in a desktop browser, from a single codebase in React with TypeScript. It needs a local database for offline editing and local scheduled notifications.

## Options considered

1. **Expo (React Native).** Native UI components, a large ecosystem and good tooling. The UI is written with React Native components instead of HTML/CSS, and the web version goes through react-native-web, which behaves differently from a regular website.
2. **Capacitor.** A regular React web app (HTML/CSS) running in a native WebView, with plugins for native features. The browser version is the same app, with no translation layer.

## Decision

Capacitor, with `@capacitor-community/sqlite` as the local database and `@capacitor/local-notifications` for notifications. The main reason is existing knowledge: the UI is written in the HTML and CSS the developer already knows, instead of React Native components that would have to be learned first. It also keeps one skill set for Android and the web, and makes the web version a first-class target instead of a side effect.

## Consequences

- Positive: one codebase and one styling system for Android and the browser; standard web tooling (Vite, Vitest, browser dev tools).
- Negative: a WebView is less smooth than native components for heavy animations; native features depend on plugins, some maintained by the community; on the web, SQLite runs through WebAssembly with storage in IndexedDB, which needs separate testing.
