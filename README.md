# SIM activation (Android, Kotlin)

_Working notes for a small project. Usable as a starting point; not hardened for production._

## Where it is at

Watches the live camera at the agent phone and reports one decision per subscriber per cooldown window. The use case I had in mind: a retail agent activates a sim by confirming the buyer is the person on the id they presented.

FaceOnLive provides the engine ([Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android), [liveness](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Android)); this project is the use-case code on top of it.

## What I learned

- Frames are dropped on purpose: one engine call at a time, with a minimum gap, or the phone gets hot.
- Keep the camera at face height. Looking down at a tablet on a wall gives poor templates.
- The analyzer closes every `ImageProxy`. If you add code that holds one, close it or the preview freezes.
- Agents are in shops with mixed lighting and shaky hands. Take the still on a tap instead of grabbing a moving frame.

## Rough edges

- No instrumented tests that need a licence, so the SDK calls are only exercised by hand.
- The UI is deliberately plain.
- Thresholds (0.80 match, 0.55 liveness) are a first guess, not a measurement.

## Next

- [x] Continuous camera stream with a throttled analyzer
- [ ] Hold-to-confirm to avoid walk-by triggers
- [ ] Sound and vibration feedback
- [ ] Per-person cooldown persisted across restarts
- [ ] Door relay output over HTTP

## Running it

- **SDK:** `app/libs/` needs the FaceOnLive aar; it comes from https://github.com/FaceOnLive/Face-Recognition-SDK-Android.
- **Licence:** You need a licence key. The machine code comes from `FaceSdk.machineCode(context)`; put the key you get back in `local.properties` as `face.license`.
- **Build:** Import the project in Android Studio. It builds with compileSdk 34 and minSdk 24.
- **Device:** Deploy to a phone, not an emulator.
- **Try it:** Grant the camera permission and stand in front of the phone. The banner changes when someone is recognised.

## See also

Part of a bigger sign-up flow? There is a server-side agent for the whole thing: [FaceOnLive/idv-agent](https://github.com/faceonlive/idv-agent).
