
name: MoiFiltry Android APK Build

on:
  push:
    branches:
      - main
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: moi-filtry-android-build
  cancel-in-progress: false

jobs:
  build:
    name: Build Android APK
    runs-on: ubuntu-latest
    timeout-minutes: 30

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Java 17
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Locate Android project
        id: project
        shell: bash
        run: |
          set -euo pipefail

          SETTINGS_FILE=$(find . -type f \
            \( -name settings.gradle -o -name settings.gradle.kts \) \
            -not -path '*/.gradle/*' \
            -not -path '*/build/*' | head -n 1)

          if [ -z "$SETTINGS_FILE" ]; then
            echo "ERROR: Android settings.gradle not found"
            exit 1
          fi

          PROJECT_DIR=$(dirname "$SETTINGS_FILE")
          PROJECT_DIR=$(realpath "$PROJECT_DIR")

          echo "project_dir=$PROJECT_DIR" >> "$GITHUB_OUTPUT"

          echo "Android project: $PROJECT_DIR"

      - name: Check Gradle wrapper
        shell: bash
        run: |
          set -euo pipefail

          PROJECT_DIR="${{ steps.project.outputs.project_dir }}"

          if [ ! -f "$PROJECT_DIR/gradlew" ]; then
            echo "ERROR: gradlew not found in $PROJECT_DIR"
            exit 1
          fi

          chmod +x "$PROJECT_DIR/gradlew"

      - name: Build APK
        shell: bash
        run: |
          set -euo pipefail

          PROJECT_DIR="${{ steps.project.outputs.project_dir }}"

          cd "$PROJECT_DIR"

          echo "Starting Android build..."

          ./gradlew --no-daemon --stacktrace assembleDebug

          echo "Gradle build finished successfully."

      - name: Verify APK
        id: verify
        shell: bash
        run: |
          set -euo pipefail

          PROJECT_DIR="${{ steps.project.outputs.project_dir }}"
          APK_DIR="$PROJECT_DIR/app/build/outputs/apk/debug"

          if [ ! -d "$APK_DIR" ]; then
            echo "ERROR: APK directory does not exist"
            exit 1
          fi

          APK=$(find "$APK_DIR" -maxdepth 1 \
            -type f -name '*.apk' | head -n 1)

          if [ -z "$APK" ]; then
            echo "ERROR: APK file was not generated"
            exit 1
          fi

          echo "APK successfully generated:"
          ls -lh "$APK"

          echo "apk_path=$APK" >> "$GITHUB_OUTPUT"

      - name: Upload APK artifact
        uses: actions/upload-artifact@v4
        with:
          name: MoiFiltry-98-APK
          path: ${{ steps.verify.outputs.apk_path }}
          if-no-files-found: error
          compression-level: 0
          retention-days: 14

      - name: Build summary
        if: success()
        run: |
          echo "## MoiFiltry APK successfully built" >> "$GITHUB_STEP_SUMMARY"
          echo "APK uploaded as MoiFiltry-98-APK" >> "$GITHUB_STEP_SUMMARY"
          
