<p align="center">
  <img src=".github/assets/logo.svg" alt="Dart Bank CLI logo" width="160">
</p>

<h1 align="center">Dart Bank CLI</h1>

<p align="center">
  A small terminal bank simulation written in Dart.
</p>

<p align="center">
  <a href="#features">Features</a> ·
  <a href="#requirements">Requirements</a> ·
  <a href="#getting-started">Getting started</a> ·
  <a href="#project-structure">Project structure</a>
</p>

Dart Bank CLI simulates a bank application in the terminal. It was written as an assignment for HadwareAndro's Dart course. Accounts live in memory only and are gone when the program exits.

## Features

- Numbered main menu for the "ABC Bank".
- Open an account with a name, email and password.
- List all accounts opened in the current session.
- Number input is validated and asked again until it is valid.

## Requirements

| Tool | Version |
|---|---|
| Dart SDK | 3.2.2 or newer (`pubspec.yaml` allows `^3.2.0`) |

The package has no dependencies.

## Getting started

```bash
git clone https://github.com/enesthedev/dart-console-bank-example.git
cd dart-console-bank-example
dart pub get
dart run lib/startup.dart
```

## Project structure

```
lib/
├── startup.dart            # entry point (main)
├── app/my_app.dart         # main menu and in-memory account list
├── interfaces/screen.dart  # Screen base class
├── models/account.dart     # Account model
├── screens/terminal/       # open account, list accounts, back-to-menu screens
└── utils/                  # number input helpers
```
