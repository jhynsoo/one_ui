# one_ui_example

A Flutter app that demonstrates every public `one_ui` widget and ink effect.

Run all commands below from the `example` directory.

## Run the catalog

```shell
flutter pub get
flutter run -d chrome
```

The catalog includes dedicated pages for app bars and views, bottom
navigation, buttons, dialogs, popup menus, switches, sliders, and ink effects.
Each interaction displays an observable status so it can be checked manually
and by the integration test.

The color controls switch between light and dark themes and between the built-in
One UI palette and Material You. Material You uses the device's dynamic colors
when available, with a configurable seeded `ColorScheme` fallback.

## Android

Use Flutter 3.35.7 with JDK 21 for the Android example. With an Android
device or emulator connected, run:

```shell
flutter pub get --enforce-lockfile
flutter run
```

Run these commands with the checked-in `pubspec.lock`. Newer Flutter versions
can change the lockfile when resolving dependencies.

The example uses Gradle 8.14, Android Gradle Plugin 8.11.1, and Kotlin 2.2.20,
which are below [Flutter 3.50's Android build requirements](https://docs.flutter.dev/release/breaking-changes/android-build-tool-minimum-versions).
This limitation applies to the example project, not to the Android build
configuration of apps that depend on `one_ui`.

## Test the catalog

To run the widget tests:

```shell
flutter test
```

For the web integration test, start ChromeDriver in the first terminal and
leave it running:

```shell
chromedriver --port=4444
```

Then run the catalog flow from the `example` directory in a second terminal:

```shell
flutter drive \
  --driver=test_driver/integration_test.dart \
  --target=integration_test/widget_catalog_test.dart \
  -d web-server \
  --browser-name=chrome \
  --release
```

The Chrome flow requires a matching ChromeDriver on `PATH`. The Flutter
[integration-testing guide](https://docs.flutter.dev/testing/integration-tests#test-in-a-web-browser)
documents how to install it with `@puppeteer/browsers`.
