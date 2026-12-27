
name: Compilar Galeria Android

on:
  workflow_dispatch:
  push:
    branches: [ main ]

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Descargar codigo
        uses: actions/checkout@v4

      - name: Instalar Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Instalar Android SDK
        uses: android-actions/setup-android@v3

      - name: Preparar SDK
        run: sdkmanager "platforms;android-36" "build-tools;36.0.0"

      - name: Instalar Gradle
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.13'

      - name: Compilar APK
        run: gradle assembleDebug
        working-directory: GaleriaSinAnuncios

      - name: Guardar APK
        uses: actions/upload-artifact@v4
        with:
          name: GaleriaSinAnuncios-APK
          path: GaleriaSinAnuncios/app/build/outputs/apk/debug/app-debug.apk
