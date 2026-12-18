# DummyInvoice · Flutter invoicing project

A Flutter project for organizing business profiles, clients and line items used in invoicing. The app separates screens, view models and data access. It uses Provider for state management and sqflite for local storage.

## Run locally

Use a Flutter SDK with a compatible Dart version (see `pubspec.yaml`) and a connected Android device or emulator.

```sh
git clone https://github.com/safeeullahk/-Inovoice-app.git invoice-app
cd invoice-app
flutter pub get
flutter run
```

## Try the client workflow

Complete onboarding, add a fictional client and open the client details. Edit the name and return to the client list to check that the change appears. Use sample records for demonstrations.

## Explore the code

- [App entry point and providers](lib/main.dart)
- [Client records](lib/pages/client_page/)
- [Line items](lib/pages/items_page/)
- [Business profile](lib/pages/profile_page/)

[View my Flutter portfolio](https://safeeullahk.github.io/app-development-portfolio/)
