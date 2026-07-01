# Ball Launch

## Summary

Ball Launch is an active cross-platform 2D physics puzzle game built as a modern web-first codebase. The project targets browser, mobile wrappers, and web game portals from one shared source where possible.

## Role

Solo developer:

- gameplay systems
- physics tuning
- UI/HUD
- level editor
- Firebase-backed community features
- mobile/web packaging
- release checklist and QA workflow

## Core Features

- 2D physics puzzle gameplay
- campaign levels
- in-browser level editor
- custom local levels with autosave
- community level publish/update/delete flow
- likes for community levels
- mobile-oriented HUD and responsive layout
- test hooks and browser automation support

## Technology

- JavaScript ES modules
- Vite
- PixiJS 8 renderer
- Planck.js physics
- Firebase Auth
- Firestore
- Cloud Functions
- Firebase App Check
- Firestore security rules
- Capacitor for Android/iOS packaging
- Playwright for local verification

## Engineering Notes

The project is built around a web-first runtime with platform adapters instead of separate game forks. This keeps gameplay logic shared while still allowing target-specific packaging for web portals and mobile wrappers.

Important engineering work includes:

- separating editor, runtime, and platform flows
- keeping mobile controls usable in narrow and landscape viewports
- designing a publish/update/delete flow for community levels
- hardening Firestore rules and backend functions
- maintaining release checklists for web, Yandex Games, Android, and iOS targets

## Status

Active development / pre-release hardening. The project is not presented here as a fully shipped mobile product; it is a current flagship engineering project showing modern game architecture and cross-platform preparation.

