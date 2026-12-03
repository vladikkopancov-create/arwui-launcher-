# Zberix Launcher — Android starter

Проект содержит первый экран лаунчера на Kotlin + Jetpack Compose.

## Важно
Это исходный проект, не готовый APK. В среде подготовки нет Android SDK/Gradle, поэтому APK здесь собрать не удалось. Кроме того, запуск Minecraft Java, авторизация Microsoft, установка Fabric и загрузчик модов ещё не реализованы.

## Сборка
Открой папку в Android Studio на компьютере, дождись Gradle Sync и выбери Build → Build APK(s).

## Автоматическая сборка
В проект добавлен GitHub Actions workflow. Для его работы в репозитории должен присутствовать Gradle Wrapper (`gradlew`, `gradlew.bat`, `gradle/wrapper/*`). Создай его в Android Studio/Gradle командой `gradle wrapper --gradle-version 8.9`, затем загрузи проект в GitHub. Открой вкладку Actions и запусти Build Zberix Launcher APK. APK будет доступен в Artifacts.
