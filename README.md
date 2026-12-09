name: Build APK

on:
  push:
    branches:
      - main
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Unzip project
        run: |
          mkdir app-src
          unzip east-pwo-keyboard-android.zip -d app-src

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - uses: gradle/actions/setup-gradle@v3
        with:
          gradle-version: '8.5'

      - name: Build debug APK
        run: gradle assembleDebug
        working-directory: app-src

      - uses: actions/upload-artifact@v4
        with:
          name: EastPwoKeyboard-apk
          path: app-src/app/build/outputs/apk/debug/app-debug.apk
