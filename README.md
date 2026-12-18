# TecBlog

A Flutter blog app with screens for reading and managing articles. The Dart package is named `tecapplication`, so local imports use that name even though the repository is called TecBlog.

## Run locally

Choose a Flutter SDK with **Dart >=3.2.5 and <4.0.0**. Check your environment with `flutter --version` and `flutter doctor`, then connect a device or start an emulator.

```sh
git clone https://github.com/amin-dmi/tecBlog.git
cd tecBlog
flutter pub get
flutter devices
flutter run
```

If several targets are available, replace DEVICE_ID in `flutter run -d DEVICE_ID` with a device ID from the list. Article content may depend on network access and backend availability.

## Where to start reading the code

| File | Purpose |
| --- | --- |
| [main.dart](lib/main.dart) | App entry point and initial splash screen |
| [binding.dart](lib/binding.dart) | GetX dependency bindings |
| [mainScreen.dart](lib/view/main_Screen/mainScreen.dart) | Main screen |
| [single.dart](lib/view/articles/single.dart) | Individual article view |
| [manage_article.dart](lib/view/articles/manage_article.dart) | Article management screen |
| [pubspec.yaml](pubspec.yaml) | SDK constraint, dependencies, fonts and assets |

## Development checks

Run `flutter analyze` for static analysis and `flutter test` to run the test suite.
