# Xiaomi Home

**Официальный плагин [YaJarvis](https://github.com/newfpv/YaJarvis)** · Rust · v1.0.3

Устройства из аккаунта Xiaomi Home: свойства и действия MIoT, в том числе по домашней сети.

[![release](https://img.shields.io/github/v/release/newfpv/yajarvis-plugin-xiaomi?color=23232e&labelColor=14141b&style=flat-square)](https://github.com/newfpv/yajarvis-plugin-xiaomi/releases/latest)
[![build](https://img.shields.io/github/actions/workflow/status/newfpv/yajarvis-plugin-xiaomi/release.yml?label=build&color=23232e&labelColor=14141b&style=flat-square)](https://github.com/newfpv/yajarvis-plugin-xiaomi/actions)
[![license](https://img.shields.io/badge/license-MIT-23232e?color=23232e&labelColor=14141b&style=flat-square)](LICENSE)

## Что умеет

- Вход в аккаунт Xiaomi Home из панели.
- Свойства и действия MIoT: включить, выключить, узнать показания, запустить режим.
- Локальный протокол miIO для поддерживаемых устройств.
- Ассистент сам управляет устройствами по смыслу фразы.

## Примеры

| Скажите | Что будет |
|---|---|
| «Включи увлажнитель» | Готово |
| «Какая влажность?» | Показание датчика |
| «Запусти пылесос» | Уборка началась |

## Установка

1. Откройте панель колонки с YaJarvis 0.10.0 или новее.
2. **Плагины → Каталог → Xiaomi Home → Установить.**

Колонка скачает архив из [последнего релиза](https://github.com/newfpv/yajarvis-plugin-xiaomi/releases/latest), сверит `SHA256SUMS` и дальше будет обновлять плагин сама.

## Настройки

Настраивается на странице плагина в панели: «Плагины» → «Xiaomi Home». Там же вход в аккаунт, если он нужен.

## Доступ

- Отдельный процесс, общается с ядром по JSON-RPC через stdin/stdout.

## Как устроен

```
plugin.json      манифест: id, версия, права
lib/             логика плагина (библиотека)
plugin/src/      процесс плагина: JSON-RPC с ядром
build.sh         сборка arm64 и armv7
.github/         тесты, сборка и релиз по тегу
```

## Разработка

```sh
cargo test --locked --workspace   # тесты
sh build.sh                       # dist/jarvis-plugin-arm64.zip и jarvis-plugin-armv7.zip
PLUGIN_ARCHES=android-arm64 sh build.sh   # dist/jarvis-plugin-android-arm64.zip (Android, нужен ANDROID_NDK_HOME)
```

Для `build.sh` нужны Rust, [zig](https://ziglang.org) и `cargo-zigbuild`.

**Выпуск версии.** Поднимите `version` в `plugin.json` и отправьте тег:

```sh
git tag v1.2.3 && git push origin v1.2.3
```

GitHub Actions соберёт архив и `SHA256SUMS` и опубликует релиз. Версию в каталоге обновите в
[`plugins/index.json`](https://github.com/newfpv/YaJarvis/blob/main/plugins/index.json) ядра.

Свой плагин можно начать с этого репозитория — как писать плагины, рассказано в [PLUGIN-AGENT.md](https://github.com/newfpv/YaJarvis/blob/main/docs/PLUGIN-AGENT.md).

## Лицензия

MIT
