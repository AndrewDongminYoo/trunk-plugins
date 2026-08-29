# dart

## Installation

Trunk downloads and manages a Dart SDK for this linter, which is the right setup for Dart projects
that do not manage an SDK of their own. Enable an explicit version, or omit it to take
`known_good_version`:

```yaml
lint:
  enabled:
    - dart@<version>
```

## Flutter and fvm Projects

Dart is both the SDK and the linter, which places this plugin closer to `gofmt` and `clippy` than to
`prettier` or `eslint`. A project managed by [Flutter](https://docs.flutter.dev/release/archive) or
[fvm](https://fvm.app) does not merely prefer a Dart version: the SDK is pinned by the Flutter
release it builds against, and `pubspec.yaml` states the constraint. For those projects, run the
linter against the SDK the project already builds and analyzes with:

```yaml
lint:
  enabled:
    - dart@SYSTEM
```

`dart format` output changes between SDK releases, so the formatter's version needs to be decided by
the project rather than by the machine that happens to run it. Without a selector the linter prefers
a `dart` found on `PATH` and falls back to the SDK it downloads, so the same repository can be
formatted by two different releases depending on whether a Dart SDK is installed. That difference
surfaces as formatting churn in a diff rather than as an error.

`SYSTEM` removes the fallback instead of reordering it. When no `dart` is on `PATH`, the linter
fails and reports its files as unchecked, so a missing SDK is visible rather than quietly replaced
by another version.

## Notes

The version selector governs which SDK the linter runs, not what the analyzer can resolve.
`dart analyze` reads `analysis_options.yaml`, and an `include:` pointing at a package resolves only
after `dart pub get` or `flutter pub get` has run. An unresolved include is not reported as an
error, so run this linter where packages are already resolved.
