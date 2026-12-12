# Visitation desk check on React Native

Confirms approved visitors at a secure facility desk. Written in TypeScript, targeting React Native.

The desk captures a face and matches it to the pre-cleared visitor record before entry.

The face matching runs through the FaceOnLive SDK, so photos never leave your device or server.

## Getting started

1. Run `npm install`.
2. Link the `face-recognition-sdk` module. Its README covers the native steps.
3. Start the app with `npx react-native run-android` or `run-ios`.

## Files

- `App.tsx`
- `package.json`

## Gotchas

Activation is a one-time call per launch. Cache the result instead of activating on every screen.

## Going further

I trimmed this down from the FaceOnLive [idv-agent](https://github.com/faceonlive/idv-agent); grab that if you want the complete version.

Lift whatever's useful here into your own project.
