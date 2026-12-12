# Limrun Expo Test App

This is a small Expo Go app built for Limrun automated testing examples. It
exposes stable React Native `testID`s so frameworks like Detox and Maestro can
drive a visible end-to-end flow on a Limrun remote iOS simulator.

## Run With Expo Go

```bash
npm install
npm run tunnel
```

Copy the `exp://` tunnel URL from Expo CLI and use it as `EXPO_URL` in a
Limrun TypeScript SDK example such as `examples/detox-ios` or
`examples/maestro-ios`.

Tunnel support is included through the local `@expo/ngrok` dev dependency.

## Test Contract

The Limrun example expects these stable selectors:

- `demo-home-screen`
- `demo-home-title`
- `demo-counter-value`
- `demo-increment-button`
- `demo-decrement-button`
- `demo-name-input`
- `demo-submit-name-button`
- `demo-greeting-message`
- `demo-open-detail-button`
- `demo-detail-screen`
- `demo-automation-switch`
- `demo-complete-task-button`
- `demo-success-message`
- `demo-reset-button`

Examples also assert the visible text `Limrun Expo Test App`,
`Hello, Limrun!`, and `Success: Limrun completed the automated test flow.`

The app intentionally avoids custom native modules so it can run inside Expo Go.

## Docs

See [Run Detox tests](https://docs.limrun.com/testing/detox) and
[Run Maestro flows](https://docs.limrun.com/testing/maestro) in the Limrun docs.
