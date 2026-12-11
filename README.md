# Loan Application Selfie Check using FaceOnLive SDK Flutter Dart

> Verify the applicant during an online loan application.

**Engine:** Flutter plugin, on device  
**Deployment:** Offline on device  
**Language:** Dart  
**SDK repo:** [Face-Recognition-SDK-Flutter](https://github.com/FaceOnLive/Face-Recognition-SDK-Flutter)

## Run it

1. Run `flutter pub get`.
2. Point the `face_recognition_sdk` path dependency at the plugin.
3. Run `flutter run` on an Android or iOS device.

## Troubleshooting

- **Activation fails.** Licenses are bound to the app ID or bundle ID. Check that the key was issued for this app.
- **UI freezes.** Run engine calls on a background thread, never the main thread.

## How it works

```
Camera  ->  App (Dart)  ->  FaceOnLive engine on device  ->  decision
```

The SDK does the biometric work on-premise. This project only moves data between the screen and the SDK and turns the result into a decision.

## Files

- `lib/main.dart`
- `lib/checker.dart`
- `pubspec.yaml`

## About the use case

Lenders combine a selfie match with document checks. Store the liveness and match scores with the application.

This is a starting point, not a finished product. Tune the match and liveness thresholds to your own risk policy.
