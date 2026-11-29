# Black-box тесты Alkaa

2 сценария через UI Automator. Проверены создание задачи, переходы между списком, карточкой и поиском, а также пустой результат поиска

На Pixel 9 Pro XL с Android 15 оба теста прошли

```sh
./gradlew --no-configuration-cache :app:connectedDebugAndroidTest \
  -Pandroid.testInstrumentationRunnerArguments.class=com.escodro.alkaa.course.AlkaaBlackBoxTest
```

[Отчёт Allure](black-box-allure.html) можно скачать и открыть в браузере
