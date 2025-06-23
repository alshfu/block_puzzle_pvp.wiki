# Конфигурация проекта для macOS

Настройка Flutter-проекта с Firebase для macOS требует выполнения нескольких обязательных шагов в среде Xcode. Эти шаги обеспечивают корректную работу нативных SDK Google и Apple.

### Шаг 1: Полная очистка и пересоздание (рекомендуется)

Если вы столкнулись с трудноразрешимыми ошибками сборки, начните с чистого листа. В терминале, из корневой папки проекта:
```bash
flutter clean
rm -rf macos
flutter create --platforms=macos .
```
Это создаст новую, стандартную структуру папки `macos`.

### Шаг 2: Откройте проект в Xcode

Всегда открывайте файл `macos/Runner.xcworkspace`, а не `Runner.xcodeproj`, так как `.xcworkspace` содержит ссылки на зависимости (Pods).

### Шаг 3: Настройте `GoogleService-Info.plist`

Это **самый важный шаг** для связи с Firebase.

1.  **Скачайте файл:** В настройках вашего проекта Firebase скачайте актуальный `GoogleService-Info.plist` для вашего iOS-приложения.
2.  **Добавьте в проект:** Перетащите скачанный файл в папку `Runner/Runner` в навигаторе проектов Xcode.
3.  **Подтвердите опции:** В появившемся диалоговом окне убедитесь, что установлены галочки:
    * **"Copy items if needed"**
    * **"Add to targets: Runner"**
4.  **Добавьте в ресурсы сборки:**
    * Выберите цель (target) `Runner`.
    * Перейдите во вкладку **"Build Phases"**.
    * Раскройте секцию **"Copy Bundle Resources"**.
    * Нажмите **"+"** и добавьте `GoogleService-Info.plist` в этот список.

### Шаг 4: Настройте `Info.plist` (URL Schemes)

1.  **Откройте `Info.plist`:** В Xcode перейдите на вкладку "Info" для цели `Runner`.
2.  **Добавьте URL Type:** Внизу найдите секцию "URL Types" и нажмите "+".
3.  **Введите URL Scheme:** В поле `URL Schemes` вставьте ваш **`REVERSED_CLIENT_ID`**, который можно найти внутри файла `GoogleService-Info.plist`.
4.  **Добавьте GIDClientID:** В том же `Info.plist`, через "Add Row", добавьте новый ключ `GIDClientID` и вставьте в его значение ваш **`CLIENT_ID`** (также из `GoogleService-Info.plist`).

### Шаг 5: Настройте права (Capabilities)

1.  **Перейдите в "Signing & Capabilities"** для цели `Runner`.
2.  **Добавьте App Sandbox:** Нажмите `+ Capability` и выберите `App Sandbox`.
3.  **Включите сеть:** Внутри "App Sandbox" поставьте галочки:
    * `Outgoing Connections (Client)` (для доступа к Firebase).
    * `Incoming Connections (Server)` (для работы отладчика Flutter).
4.  **Добавьте Keychain Sharing:** Нажмите `+ Capability` и выберите `Keychain Sharing`. Это необходимо для сохранения токенов аутентификации.
    * **Внимание:** Эта возможность требует наличия платного аккаунта Apple Developer. Без него сборка с этим правом завершится ошибкой.

### Шаг 6: Установите версию macOS

1.  **Перейдите в "Build Settings"**.
2.  Найдите `MACOSX_DEPLOYMENT_TARGET`.
3.  Установите значение **`10.15`** как для **PROJECT `Runner`**, так и для **TARGETS `Runner`**.

После выполнения всех этих шагов ваш проект готов к запуску на macOS.

---
**Предыдущий раздел:** [[Service Layer (Firebase)|Сервисный слой (Firebase)]]
**Следующий раздел:** [[Web Configuration|Конфигурация Веб]]
