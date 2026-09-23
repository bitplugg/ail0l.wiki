# Сборка из исходников

## Структура

| Модуль | Назначение |
|---|---|
| `app` | Android-приложение: UI (Compose), агент, память, синк, настройки |
| `llama` | Нативный модуль: llama.cpp (JNI обёртка `com.arm.aichat`) + wrapper `ai_chat.cpp` |

llama.cpp подтягивается через **FetchContent** при сборке (нужны интернет и git).

## Требования

- JDK 17
- Android SDK: platform 35, build-tools 35.0.0, NDK 29, CMake 3.31+
- Поддерживаемая целевая платформа: `arm64-v8a`

## Сборка

```bash
chmod +x gradlew
./gradlew assembleDebug   # отладочный APK
./gradlew assembleRelease # релизный APK (подписывается debug-ключом, если нет keystore)
```

APK появляется в `app/build/outputs/apk/{debug,release}/`.

## Автовыбор модели

При первом запуске `ProvisionManager` подбирает GGUF-модель из каталога `ModelCatalog` под параметры устройства (ОЗУ, ядра, ABI) и скачивает её с Hugging Face. Параметры генерации по умолчанию:

- контекст — из настроек (128–4096),
- **n_batch/n_ubatch** — автоматически под объём ОЗУ (512 на 4 ГБ … 2048 на 8+ ГБ),
- потоки CPU — авто, с резервом 2 ядра.

## CI

GitHub Actions (`release.yml`) собирает release-APK для каждого тега `v*` и публикует его в Releases вместе с автогенерируемым changelog между тегами.