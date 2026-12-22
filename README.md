# Hungi data

Learning data for the Hungi app. The app reads `manifest.json`, compares versions and, when the learner agrees, downloads what is new. Each file must match the size and SHA-256 in the manifest, so files changed by hand are refused.

## Licences

- `content-<version>.bin`: lessons and practice exams, encrypted. Copyright Hungi, all rights reserved.
- `dict-<lang>-<version>.zip`: dictionaries into Vietnamese (SQLite), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Sources, changes and required notices: [NOTICE.md](NOTICE.md).
