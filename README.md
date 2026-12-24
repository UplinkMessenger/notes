[![Uplink Notes · View the latest CI results](https://raw.githubusercontent.com/UplinkMessenger/Uplink/project-status/notes.svg)](https://uplinkmessenger.com/tests/?repo=notes)

[![Notes CI](https://uplinkmessenger.com/ci-badges/notes.svg)](https://github.com/UplinkMessenger/notes/actions/workflows/test.yml?query=branch%3Amain)

Edit Markdown in Flutter and merge changes to the same note across devices.

**[Notes guide](https://uplinkmessenger.com/docs/notes/)  ·  [Dart API](lib/uplink_notes.dart)  ·  [Upstream code](UPSTREAM.md)**

Flutter resolves the pinned [Glacier](https://github.com/UplinkMessenger/glacier-flutter) and [Icons](https://github.com/UplinkMessenger/icons) repositories when you run the tests. The math renderer and its fonts are included under `third_party`.

```sh
flutter pub get
flutter test --no-pub
```

Uplink pins a reviewed commit of this repository. Its application manifests override Glacier and Icons together so the editor uses the host's controls. Run the full macOS suite here and check the editor inside Uplink before advancing that pin.
