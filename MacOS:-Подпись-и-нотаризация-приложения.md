При распространении приложения за пределами Mac App Store необходимо выполнить его подпись сертификатом Apple Developer ID и нотаризацию.

**Подпись (Code Signing)** подтверждает издателя приложения и позволяет macOS проверить, что файлы приложения не были изменены после подписания.

**Нотаризация (Notarization)** – автоматическая проверка приложения сервисом Apple. После успешной проверки Apple выдаёт специальный билет (Notarization Ticket), который позволяет Gatekeeper распознавать приложение как проверенное.

Для выполнения этих операций используются сертификат `Developer ID Application` и утилиты macOS: `codesign`, `notarytool`, `stapler`.

## 1. Подготовка macOS

Для выполнения подписи и нотаризации необходимы:

- JDK 25.
- Сертификат `Developer ID Application`.
- Приватный ключ сертификата.
- Промежуточный сертификат Apple.
- Apple ID, связанный с Apple Developer Account.
- App-Specific Password.
- Team ID.

### Установка сертификатов

В полученном комплекте должны находиться:

- `Certificates.p12` – сертификат вместе с приватным ключом.
- `DeveloperIDG2CA.cer` – промежуточный сертификат Apple.

Импортируем сертификаты в Keychain:

```
security import ./DeveloperIDG2CA.cer \
  -k ~/Library/Keychains/login.keychain-db

security import ./Certificates.p12 \
  -k ~/Library/Keychains/login.keychain-db
```

При импорте `Certificates.p12` указываем предоставленный пароль.

Проверяем наличие сертификата:

```
security find-identity -v -p codesigning
```

В результате должна присутствовать запись вида:

```
Developer ID Application: Имя Фамилия (TEAM_ID)
1 valid identities found
```

### Настройка Notary Service

Для авторизации используется Apple ID и App-Specific Password.

App-Specific Password создаётся на сайте https://account.apple.com/ в разделе Sign-In and Security → App-Specific Passwords.

Сохраняем учётные данные в Keychain:

```
xcrun notarytool store-credentials "StarterNotary" \
  --apple-id "APPLE_ID" \
  --team-id "TEAM_ID"
```

При запросе вводим App-Specific Password.

`StarterNotary` – название сохранённого профиля, который будет использоваться при последующих обращениях к Notary Service.

## 2. Создание и подпись приложения

Предполагается, что JRE уже создана через `jlink`, а fat JAR подготовлен после сборки Maven.

Указываем JDK:

```
export JAVA_HOME=$(/usr/libexec/java_home -v 25)
```

Создаём директорию и выполняем сборку:

```
mkdir -p dist/signed

"$JAVA_HOME/bin/jpackage" \
  --type app-image \
  --name Starter \
  --input input \
  --main-jar starter-core.jar \
  --main-class by.gdev.Launcher \
  --runtime-image ../libs/runtime-25 \
  --mac-sign \
  --mac-signing-key-user-name "Имя Фамилия" \
  --dest dist/signed \
  --verbose
```

Для Intel x64 дополнительно указываем параметр графического движка:

```
--java-options "-Dprism.order=es2,sw" \
```

На Apple Silicon (ARM64) этот параметр не требуется, JavaFX самостоятельно выбирает графический движок.

В результате получаем подписанное приложение:

```
dist/signed/Starter.app
```

## 3. Создание и подпись DMG

Создаём DMG из подписанного приложения:

```
mkdir -p dist/release

"$JAVA_HOME/bin/jpackage" \
  --type dmg \
  --name Starter \
  --app-image dist/signed/Starter.app \
  --dest dist/release \
  --verbose
```

Подписываем DMG сертификатом Developer ID Application:

```
codesign \
  --force \
  --sign "Developer ID Application: Имя Фамилия (TEAM_ID)" \
  --timestamp \
  dist/release/Starter-1.0.dmg
```

## 4. Нотаризация DMG

Отправляем DMG на проверку Apple:

```
xcrun notarytool submit \
  dist/release/Starter-1.0.dmg \
  --keychain-profile "StarterNotary" \
  --wait
```

При успешной нотаризации получаем:

```
status: Accepted
```

## 5. Прикрепление билета нотаризации

После получения статуса `Accepted` прикрепляем билет к DMG:

```
xcrun stapler staple \
  dist/release/Starter-1.0.dmg
```

Проверяем результат:

```
xcrun stapler validate \
  dist/release/Starter-1.0.dmg
```

Дополнительно проверяем через Gatekeeper:

```
spctl -a -t open \
  --context context:primary-signature \
  -v dist/release/Starter-1.0.dmg
```

Ожидаемый результат:

```
dist/release/Starter-1.0.dmg: accepted
source=Notarized Developer ID
```

На этом создание подписанного и нотариально заверенного DMG завершено.

## 6. Сборка для разных архитектур

Процесс создания, подписи и нотаризации одинаков для Intel x64 и Apple Silicon ARM64.

Необходимо учитывать только следующие отличия:

- Для Intel используются JDK и JavaFX JMODS x64.
- Для Apple Silicon используются JDK и JavaFX JMODS AArch64.
- JRE создаётся отдельно для каждой архитектуры.
- Для Intel x64 используется параметр `--java-options "-Dprism.order=es2,sw"`.
- Для ARM64 этот параметр не требуется.

Остальные команды `jpackage`, `codesign`, `notarytool` и `stapler` одинаковы для обеих архитектур.