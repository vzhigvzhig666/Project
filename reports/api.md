# API-тесты на Ktor Client

Alkaa хранит задачи локально, поэтому для API-тестов использован DummyJSON Todos

6 тестов прошли — GET 200/404, POST 201/400 и PATCH 200/404

```sh
./gradlew --no-configuration-cache :api-tests:test
```

[Отчёт Allure](api-allure.html) можно скачать и открыть в браузере
