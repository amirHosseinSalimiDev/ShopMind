# ShopMind Android

ShopMind is an Android shopping app built with Kotlin, Jetpack Compose, Room, Koin, and LiteRT. The recommendation feature ranks available products using the current user's completed purchase history when a profile can be built; otherwise it returns a separate rating-based fallback.

## Recommendation assets

Both files are bundled under `app/src/main/assets/` and must come from the same model release:

- `recommendation_model.tflite` — LiteRT recommendation model.
- `feature_metadata.json` — feature ordering and numeric preprocessing used by the Kotlin encoder.

Each product vector has 229 float values. The model receives 458 values in this order: user profile, then candidate product. Its output is a relevance score.

## Run unit tests

From the project root on Windows:

```powershell
.\gradlew.bat :app:testDebugUnitTest
```

Recommendation tests are under `app/src/test/java/com/shopmind/recommendation/`.

## Project documents

- `Android_Recommendation_Implementation_Handoff.md` describes the recommendation contract and current integration.
- `Implementation_Plan.md` is the original design plan; use the source code and handoff for the current implementation state.
