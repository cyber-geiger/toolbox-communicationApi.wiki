# Flutter related issues 
## Unexpected behavior after an update of a package in Flutter
In some rare cases update of a preexisting software fails and misbehaves eratically.

The issue may be solved by rebuilding flutter cache structure. This may be done by invoking the following commands in the root directory of the Flutter project:
```
$ flutter clean
$ rm pubspec.lock
$ flutter pub get
```
