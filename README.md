name: Build ZodiakX RAT Demo

on:
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Extract project
        run: |
          unzip XENZ_BUGWA_Android_Phone_Build.zip
          cd XENZ_BUGWA_Android
          echo "PROJECT READY"

      - name: Setup Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Build APK
        run: |
          unzip -o XENZ_BUGWA_Android_Phone_Build.zip
          cd XENZ_BUGWA_Android
          gradle assembleDebug

      - uses: actions/upload-artifact@v4
        with:
          name: zodiakxrat
          path: XENZ_BUGWA_Android/app/build/outputs/apk/debug/app-debug.apk
