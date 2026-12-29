# Guess the Answer

A legacy Android learning project, preserved as an example of early mobile development.

## Project structure

- `app/` — Android application module, including Java source and Android resources.
- `build.gradle` — project-level Android Gradle Plugin configuration.
- `gradle/wrapper/` — pinned Gradle wrapper.

## Development environment

| Component | Recorded configuration |
| --- | --- |
| Android compile / target SDK | 29 |
| Minimum Android SDK | 14 |
| Gradle wrapper | 5.6.4 |
| Android Gradle Plugin | 3.6.3 |

Open the repository in Android Studio with a compatible historical JDK and SDK. After installing the required SDK components, try the following from the repository root:

```sh
./gradlew assembleDebug
./gradlew test
```

On Windows, use `gradlew.bat` instead. The commands have not been run as part of this documentation update. The project uses older dependencies and JCenter configuration, so a modern build may require migration.

## Status

Historical learning project; not documented as production-ready. No release, store availability, or current Android compatibility is asserted.

## Maintenance

If revisiting this project, first establish a reproducible build, then update dependencies and test on supported Android devices in a separate pull request.
