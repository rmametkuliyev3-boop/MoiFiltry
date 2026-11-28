
name: MoiFiltry Android APK Build

on:
  push:
    branches:
      - main
    paths:
      - 'MoiFiltry_98_FINAL.zip'
      - '.github/workflows/main.yml'
  workflow_dispatch:

permissions:
  contents: read

jobs:
  build:
    name: Build Android APK
    runs-on: ubuntu-latest

    steps:
      - name: Получить файлы репозитория
        uses: actions/checkout@v4

      - name: Установить Java 17
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Установить Gradle 8.7
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.7'

      - name: Проверить и распаковать ZIP
        shell: bash
        run: |
          set -euo pipefail

          ZIP_FILE="MoiFiltry_98_FINAL.zip"

          if [ ! -f "$ZIP_FILE" ]; then
            echo "ОШИБКА: Архив $ZIP_FILE не найден."
            exit 1
          fi

          mkdir -p "$RUNNER_TEMP/moi-filtry-source"
          unzip -q "$ZIP_FILE" -d "$RUNNER_TEMP/moi-filtry-source"

          echo "Архив успешно распакован."

      - name: Найти Android-проект
        id: project
        shell: bash
        run: |
          set -euo pipefail

          SRC="$RUNNER_TEMP/moi-filtry-source"

          SETTINGS=$(find "$SRC" -type f \( \
            -name settings.gradle -o \
            -name settings.gradle.kts \
          \) -print -quit)

          if [ -z "$SETTINGS" ]; then
            echo "ОШИБКА: Файл settings.gradle не найден."
            exit 1
          fi

          PROJECT_DIR=$(dirname "$SETTINGS")
          echo "project_dir=$PROJECT_DIR" >> "$GITHUB_OUTPUT"

          echo "Android-проект: $PROJECT_DIR"

      - name: Собрать APK
        shell: bash
        run: |
          set -euo pipefail

          gradle -p "$PROJECT_DIR" \
            --no-daemon \
            --stacktrace \
            assembleDebug
        env:
          PROJECT_DIR: ${{ steps.project.outputs.project_dir }}

      - name: Найти готовый APK
        id: apk
        shell: bash
        run: |
          set -euo pipefail

          PROJECT_DIR="${{ steps.project.outputs.project_dir }}"

          APK=$(find "$PROJECT_DIR" -type f \
            -path '*/build/outputs/apk/debug/*.apk' \
            -print -quit)

          if [ -z "$APK" ]; then
            echo "ОШИБКА: APK после сборки не найден."
            exit 1
          fi

          echo "Найден APK: $APK"
          echo "apk_path=$APK" >> "$GITHUB_OUTPUT"

      - name: Загрузить готовый APK
        uses: actions/upload-artifact@v4
        with:
          name: MoiFiltry-98-APK
          path: ${{ steps.apk.outputs.apk_path }}
          if-no-files-found: error
          retention-days: 14
