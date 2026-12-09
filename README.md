# KalbasovChat — Android project

Это Android-оболочка на WebView для исходного `kalbasovchat.html`.

## Как получить APK без Android Studio (через GitHub)
1. Войдите на github.com или создайте бесплатный аккаунт.
2. Создайте новый репозиторий (например, `KalbasovChat`).
3. Загрузите в репозиторий **содержимое** этой папки `kalbasovchat-android` (включая скрытую папку `.github`).
4. Откройте вкладку **Actions** репозитория.
5. Выберите workflow **Build KalbasovChat APK** и нажмите **Run workflow**. Если workflow не появился, сначала обновите страницу Actions.
6. После завершения сборки откройте запуск workflow и внизу раздел **Artifacts**.
7. Скачайте `KalbasovChat-APK.zip`, распакуйте его — внутри будет `app-debug.apk`.
8. Перенесите APK на Android-телефон и откройте его для установки. Android может попросить разрешить установку из этого источника.

## Если есть Android Studio
1. Откройте папку проекта в Android Studio.
2. Дождитесь Gradle Sync.
3. Выберите Build → Build Bundle(s) / APK(s) → Build APK(s).
4. APK появится в `app/build/outputs/apk/debug/app-debug.apk`.

Приложение загружает шрифты, Tesseract.js и jsPDF из интернета, поэтому для этих функций нужен интернет.

Важно: исходный HTML-файл сохранён в `app/src/main/assets/index.html`. Это WebView-приложение, а не отдельный серверный мессенджер.
