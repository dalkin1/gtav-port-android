<div align="center">
  <img src="gtavlogo.png" alt="GTA V Mobile Port Logo" width="220" />
  <h1>GTA V Mobile Port — Launcher (v1.9)</h1>
  <p>
    Android-лаунчер и мобильный порт <b>Grand Theft Auto V</b> с сюжетным режимом, песочницей, настройкой графики, выбором ОЗУ, импортом сохранений и поддержкой кастомных Vulkan-драйверов.
  </p>

  <p>
    <a href="https://t.me/dalkins">
      <img src="https://img.shields.io/badge/Telegram-t.me%2Fdalkins-2AABEE?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram-канал с новостями" />
    </a>
    <img src="https://img.shields.io/badge/Android-8.0%2B%20(SDK%2026)-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android 8.0+" />
    <img src="https://img.shields.io/badge/ABI-arm64--v8a-blue?style=for-the-badge" alt="arm64-v8a" />
    <img src="https://img.shields.io/badge/Version-v1.9-orange?style=for-the-badge" alt="Version 1.9" />
  </p>
</div>

---

> **Новости, обновления, патчи и файлы игры публикуются в Telegram-канале:** [**t.me/dalkins**](https://t.me/dalkins)

---

## О проекте

**GTA V Mobile Port Launcher** (`com.dalkin.gtavport`) — Android-приложение, объединяющее интерфейс лаунчера (`gtavport.html` на базе `WebView` + `AndroidBridge`), фоновый загрузчик кэша и запуск игрового процесса (`dev.muguet.GameActivity`) с нативными библиотеками и настройками конфигурации.

### Основные возможности

- **Режимы игры**:
  - **Сюжетный режим** — полноценная одиночная кампания.
  - **Песочница** — режим с модами и трейнером.
  - **GTA V Онлайн** — находится в разработке (*Скоро*).
- **Автоматическая установка кэша**:
  - Скачивание архива игры (`14.73 ГБ ZIP`) через встроенный фоновый сервис `DownloadService` в директорию `/storage/emulated/0/games/gtav/`.
  - Автоматическая распаковка и опциональное удаление ZIP-архива для экономии памяти.
- **Гибкие настройки графики и производительности**:
  - Готовые пресеты (`low`, `medium`, `high`, `ultra`, `custom`) с генерацией параметров в `files/userdata/commandline.txt` (`-shadowQuality`, `LodScale`, `-cityDensity`, `-grassQuality`, `-reflectionQuality`, `-ssao`, `-particleQuality`, `-waterQuality`, `-anisotropicQualityLevel`, `-postFX`, `-tessellation`, `-particleShadows`).
  - Настройка разрешения рендера (вплоть до нативного разрешения экрана устройства).
  - Переключатель **DRS** (динамическое снижение разрешения при нагреве и просадках FPS).
  - Упрощение шейдеров неба и облаков для повышения производительности.
  - Ограничитель кадров: `30` / `60` / `90` / `120` FPS.
  - Встроенный **FPS HUD** (`libfpshud.so`) — отображение счётчика FPS поверх игры через Vulkan `vkQueuePresentKHR`.
- **Управление памятью (ОЗУ)**:
  - Выбор объёма выделяемой оперативной памяти для игры (`Авто` или вручную от `3` до `8 ГБ`).
- **Кастомные Vulkan-драйверы**:
  - Установка пользовательских Vulkan-драйверов из `.zip`-архива и быстрое удаление драйвера через интерфейс лаунчера (`VulkanBridge`).
- **Импорт своих сохранений**:
  - Загрузка ПК-сохранений GTA V (`SGTA50000`–`SGTA50015` или `.zip`-архива) прямо из настроек игры (`SaveBridge`) с автоматическим распределением по каталогам профилей и синхронизацией путей сохранения.

---

## Системные требования

| Параметр | Требование |
| --- | --- |
| **ОС Android** | Android 8.0 Oreo (API 26) и выше (`targetSdk 34`) |
| **Архитектура CPU** | `arm64-v8a` (64-bit) |
| **Свободное место** | От ~30 ГБ на этапе скачивания и распаковки (архив занимает `14.73 ГБ`, после распаковки ZIP можно удалить) |
| **Разрешения** | Доступ ко всем файлам (`MANAGE_EXTERNAL_STORAGE`), уведомления для фоновой загрузки |

---

## Установка и первый запуск

1. Скачайте актуальный APK и следите за релизами в Telegram-канале [**t.me/dalkins**](https://t.me/dalkins).
2. Установите APK и предоставьте приложению разрешение на доступ к хранилищу (`MANAGE_EXTERNAL_STORAGE`).
3. На главном экране лаунчера нажмите кнопку установки/скачивания — кэш загрузится и распакуется в `/storage/emulated/0/games/gtav/` (или поместите готовую распакованную папку `files/` по этому пути вручную).
4. При необходимости настройте разрешение, пресет графики, объём ОЗУ, Vulkan-драйвер или импортируйте своё сохранение в разделе **Настройки**.
5. Выберите режим (**Сюжетный режим** или **Песочница**) и нажмите **Играть**.

---

## Использование сохранений и Vulkan-драйверов

### Как загрузить своё сохранение
1. Откройте **Настройки → Настройки игры** в лаунчере.
2. Нажмите кнопку импорта сохранения и выберите файл формата `SGTA50000`–`SGTA50015` либо `.zip`-архив с сохранением.
3. Лаунчер автоматически приведёт файл к нужному слоту и синхронизирует директории `saves` и профили (`Default`, `Profiles/*`, включая `.bak`-копии).

### Как установить кастомный Vulkan-драйвер
1. Подготовьте `.zip`-архив совместимого Vulkan-драйвера.
2. В разделе **Настройки → Настройки игры** выберите установку Vulkan-драйвера и укажите архив.
3. При необходимости вернуться к системному драйверу нажмите кнопку удаления драйвера в том же пункте.

---

## Сборка из исходников

Для сборки Android-приложения требуется **JDK 17** и **Android SDK (API 34)**.

```bash
cd android
```

На **Windows**:
```powershell
.\gradlew.bat assembleDebug
```

На **Linux / macOS**:
```bash
./gradlew assembleDebug
```

Готовый APK будет собран в `android/app/build/outputs/apk/debug/`.

---

## Структура репозитория

```text
gtavport/
├── gtavport.html                  # UI лаунчера (режимы, настройки, WebView-интерфейс)
├── bg.jpg / gtavlogo.png / dalkin.png
└── android/
    ├── build.gradle / settings.gradle
    └── app/
        ├── build.gradle           # Конфигурация сборки (com.dalkin.gtavport, v1.9, SDK 26..34)
        └── src/main/
            ├── AndroidManifest.xml
            ├── assets/            # Веб-ресурсы и встроенные ассеты лаунчера
            ├── cpp/               # Нативный C/C++ код (включая FPS HUD)
            ├── jniLibs/           # Предсобранные нативные библиотеки (arm64-v8a)
            └── java/com/dalkin/gtavport/
                ├── MainActivity.java       # Главная активность и AndroidBridge для WebView
                ├── GTAVApplication.java    # Инициализация процесса игры и libfpshud.so
                ├── DownloadService.java    # Фоновая загрузка и распаковка кэша
                ├── SaveBridge.java         # Импорт и синхронизация сохранений GTA V
                ├── VulkanBridge.java       # Установка и удаление кастомных Vulkan-драйверов
                └── ActivityHolder.java
```

---

## Автор и сообщество

<p>
  <img src="dalkin.png" alt="Dalkin" width="64" align="left" style="margin-right: 14px;" />
  <b>Dalkin</b> — разработчик лаунчера и мобильного порта.<br />
  Новости, обновления, патчи и обсуждение: <a href="https://t.me/dalkins"><b>https://t.me/dalkins</b></a>
</p>
