# Hotel self check-in: Jetpack Compose UI

A small Compose app that walks a guest through pick, check and result, with the state held in one ViewModel.

## When to use this

- Guests confirm they are the person on the booking at a lobby tablet before a key is issued.
- You want everything on the phone, with no server round trip
- You are happy to read and change about a dozen small Kotlin files

## When not to

- You need to check ID documents as well. Use https://github.com/faceonlive/idv-agent instead.
- You need central matching across many sites. This keeps its data on one device.
- You need a security-certified product. This is example code.

## Setup

`app/libs/` needs the FaceOnLive aar; it comes from https://github.com/FaceOnLive/Face-Recognition-SDK-Android. Copy `local.properties.example` to `local.properties` and set `face.license`. Licences are issued against a machine code (see `FaceSdk.machineCode`). Import the project in Android Studio. It builds with compileSdk 34 and minSdk 24. Run it on a real arm64 phone. The emulator camera is not good enough for liveness. Pick a photo of someone already enrolled (enrol with the gallery project first, or add records another way).

## Under the hood

`CheckViewModel` exposes a `StateFlow<CheckState>` (Idle, Working, Passed, Failed). The Compose screen renders each state, and the engine call runs on `FaceEngine.worker`, posting back to the flow.

FaceOnLive provides the engine ([Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android), [liveness](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Android)); this project is the use-case code on top of it.
