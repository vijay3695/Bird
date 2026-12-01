# Development Setup and OpenCode Instructions

## Environment
Required:
- Flutter stable SDK pinned to an exact version.
- Dart supplied by Flutter.
- Git.
- Android SDK/platform tools for local builds, or GitHub Actions for remote builds.
- Android test device/emulator.
- OpenCode configured for this repository.
- GitHub Actions enabled.

Later: macOS/Xcode for iOS builds/signing; an image editor for layered transparent PNG exports; audio editor for sound preparation.

The owner's laptop has 4 GB RAM. Prefer terminal workflows and hosted CI. Do not require a heavyweight visual editor or assume an Android emulator will run comfortably on that machine.

## Initial commands
After Phase 0 creates the Flutter project:
~~~bash
flutter doctor
flutter --version
flutter pub get
dart format .
flutter analyze
flutter test
flutter build apk --debug
~~~

Record the exact Flutter version and use it locally and in CI. Do not use an unpinned SDK for reproducible builds.

## OpenCode workflow
Before changes:
1. Inspect repository, branch and working tree.
2. Read README and relevant docs.
3. Check latest commit.
4. Identify the smallest coherent task.
5. State assumptions and planned files.

For each task:
1. Implement only the agreed milestone/scope.
2. Format code.
3. Run static analysis.
4. Run relevant tests.
5. Run full suite when practical.
6. Build Android debug APK when platform/build files change.
7. Inspect final diff.
8. Update docs/development log.
9. Report exact commands/results.

Never claim a test passed unless it ran. Never claim an APK exists unless its file or GitHub artifact is verified.

## Non-negotiable constraints
- No Unity, Godot, Three.js, Flame or other game engine.
- Puzzle logic stays pure Dart and independent of Flutter.
- No puzzle rules inside widgets or painters.
- Animation cannot decide validity, clearing or victory.
- Do not pretend missing artwork exists.
- Temporary placeholders must be clearly identified.
- Do not mass-produce art before the first rig works.
- Keep dependencies minimal; document purpose, maintenance and license.
- No backend, analytics, ads, accounts or online services in the prototype.
- Never commit signing keys, passwords or tokens.

## Git workflow
Use small reviewable commits. Suggested sequence:
- chore: initialize Flutter project
- feat: add puzzle state and movement rules
- feat: add automatic group clearing
- feat: add undo and restart
- feat: add reverse level construction
- feat: add solution replay validation
- feat: add independent solver
- feat: add custom game renderer
- feat: add layered bird rig
- feat: add idle bird animations
- feat: add bird flight animation
- feat: add synchronized group flight
- feat: add chapter environment renderer
- feat: add local progress saving
- test: add generator stress tests
- ci: add Android and iOS workflows

Do not force-push or rewrite shared history without explicit approval.

## GitHub Actions
CI should checkout, install exact pinned Flutter, resolve dependencies, format-check, analyze, run tests and generator stress tests, build Android debug APK and upload it as an artifact. Use Linux hosted runners for Android and macOS runners for iOS compatibility builds. An unsigned iOS build is not a signed distributable app.

Store signing credentials only in GitHub Actions secrets. Never commit keystores or certificates.

## Milestone report format
Include scope, files changed, commands executed, test results/counts, build result and verified artifact link (if any), known limitations and next smallest task. Avoid vague "everything is done" claims.
