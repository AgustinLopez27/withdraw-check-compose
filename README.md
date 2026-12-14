# Exchange selfie step (Android, Kotlin)

![arm64](https://img.shields.io/badge/ABI-arm64--v8a-lightgrey) ![Kotlin](https://img.shields.io/badge/Kotlin-1.9-7F52FF) ![MIT](https://img.shields.io/badge/license-MIT-green)

## Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Policy reference](#policy-reference)
- [Build and run](#build-and-run)
- [See also](#see-also)

## Overview

A small Compose app that walks a trader through pick, check and result, with the state held in one ViewModel.

`CheckViewModel` exposes a `StateFlow<CheckState>` (Idle, Working, Passed, Failed). The Compose screen renders each state, and the engine call runs on `FaceEngine.worker`, posting back to the flow.

## Architecture

```
  photo --> CheckViewModel --> FaceEngine.worker --> StateFlow<CheckState> --> Compose UI
```

Files:

- `App.kt`
- `CheckViewModel.kt`
- `FaceSdk.kt`
- `MainActivity.kt`
- `Policy.kt`

## Policy reference

| Setting | Value | What it does |
|---|---|---|
| `Policy.MATCH` | 0.85 | similarity needed to count as the same trader |
| `Policy.LIVENESS` | 0.70 | liveness score needed before a match is even tried |
| `Policy.COOLDOWN_SEC` | 30 | seconds before the same trader can trigger again |
| `Policy.MAX_FAILS` | 3 | failed tries before it hands over to a person |

## Build and run

Grab `facerecognitionsdk.aar` from https://github.com/FaceOnLive/Face-Recognition-SDK-Android and drop it in `app/libs/`. Licence: ask FaceOnLive for a key for your machine code, then set `face.license=` in `local.properties`. Import the project in Android Studio. It builds with compileSdk 34 and minSdk 24. Plug in an arm64 phone and run the `app` configuration. Pick a photo of someone already enrolled (enrol with the gallery project first, or add records another way).

## See also

- The biometric part is the FaceOnLive on-device SDK (https://github.com/FaceOnLive/Face-Recognition-SDK-Android); this repo is the app around it.
- This app only does the face. For a full ID verification flow, take a look at https://github.com/faceonlive/idv-agent.
