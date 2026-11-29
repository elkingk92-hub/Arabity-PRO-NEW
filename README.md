# عربيتي PRO — Android project

This is the complete Android project, arranged with the required `app/` directory.

## Build on GitHub Actions

1. Upload the **contents** of this ZIP to the root of a GitHub repository on the `main` branch.
2. Open the repository's **Actions** tab.
3. A push to `main` starts the workflow automatically. You can also open **Build Android APK** and choose **Run workflow**.
4. When the run succeeds, open the run and download the artifact named `Arabity-PRO-debug-apk`.

The workflow installs Gradle 8.9 directly, so this project does not need a `gradlew` file or `gradle/wrapper` directory.

## Required project layout

- `build.gradle`
- `settings.gradle`
- `gradle.properties`
- `app/build.gradle`
- `app/src/main/AndroidManifest.xml`
- `app/src/main/java/com/arabitypro/app/MainActivity.java`
- `app/src/main/assets/index.html`
- `.github/workflows/build.yml`

The app is a WebView-based Android shell that loads the Arabic interface from `app/src/main/assets/index.html`.
