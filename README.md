# Flutter example: shift start check

Here is a Flutter project in Dart that handles this case. Makes sure the right worker starts a shift on a shared device.

Worker captures at the tablet, match runs against the roster photo, and the shift starts.

Face matching is done by the FaceOnLive engine. This project only wires it up.

## Setup

1. Run `flutter pub get`.
2. Check the path to the plugin in `pubspec.yaml`.
3. Run `flutter run` on a phone. The camera doesn't work in the simulator.

## Files

- `lib/main.dart`
- `pubspec.yaml`

## Notes

The gallery lives on the device, so enrolled faces are gone after an uninstall.

I tested this on a couple of devices only. Your results may differ.
