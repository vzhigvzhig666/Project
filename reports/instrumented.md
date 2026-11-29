# Инструментальные тесты Alkaa

4 теста на Compose и Espresso. Проверены список задач, карточка, поиск и состояние без результатов

На Pixel 9 Pro XL с Android 15 все 4 теста прошли

```sh
./gradlew --no-configuration-cache :app:connectedDebugAndroidTest \
  -Pandroid.testInstrumentationRunnerArguments.class=com.escodro.alkaa.course.AlkaaInstrumentedTest
```

[Отчёт Allure](instrumented-allure.html) можно скачать и открыть в браузере
