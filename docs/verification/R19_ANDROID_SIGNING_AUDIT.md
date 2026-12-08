# R19.4B.1 — Android Signing Audit & Migration Strategy

Дата: 11 ноября 2026, Asia/Qyzylorda. Только исследование и документация.

## 1. Executive summary

**Production signing: SIGNING BLOCKED.** Release APK/AAB подписаны Android Debug,
поскольку `android/app/build.gradle.kts` явно назначает release конфигурацию debug.
Production keystore в проверенном worktree не найден. Новые ключи не создавались.
Существующие настройки, версия, applicationId, код и учебный контент не менялись.

Все шесть проверенных APK и RC1 AAB имеют один сертификат. Это допускает обычное
обновление совместимой старой установки тем же ключом при подходящем versionCode,
но не превращает сертификат в пригодный для production. Samsung не подключён:
`adb devices -l` вернул пустой список. Текущие данные/подпись телефона не проверены.

Переход на независимый production-сертификат через обычный install/update
несовместим с debug-установкой. До такого перехода нужен проверенный перенос данных
либо отдельно спроектированная ротация ключа; ни то ни другое сейчас не реализовано.
Удаление приложения не является предлагаемой стандартной процедурой.

## 2. Git и baseline

Работа выполнена только в `electrician-r19`, ветка `fix/r19-release-readiness`.
Исходный HEAD: `9b9b6bd8ae52186c00a8105f6545d5b4a65f9884`.
Начальный `git status --short` пустой. Проверены `branch -vv`, `log -5`, `rev-parse`.
`git ls-remote` подтвердил тот же SHA у main и удалённой ветки R19.
GitHub API повторно подтвердил SUCCESS существующего
[run 42256735677](https://github.com/DauletSerikson/auto-electrician-learning-app/actions/runs/42256735677)
для этого SHA. Новый workflow не запускался.

Последние пять commits: 9b9b6bd, 2b93ac4, a049395, 65b7f9d, c781ce5.
Baseline: 14 модулей, 132 урока, 1819 блоков, 764 задания, 18 кейсов,
1467 тестов. Изменение отчёта не затрагивает assets или реализацию.

## 3. Текущий Android signing и версия

Изучены pubspec, app/root/settings Gradle Kotlin DSL, gradle.properties,
main/debug manifests и ignore rules. Release использует:

```kotlin
buildTypes {
    release {
        signingConfig = signingConfigs.getByName("debug")
    }
}
```

Отдельной production `signingConfigs` нет. Один release buildType обслуживает APK
и AAB; отдельного безопасного signing для bundle не настроено.
Tracked `android/gradle.properties` содержит JVM/AndroidX/Kotlin параметры,
signing credentials там отсутствуют. Main manifest не задаёт иной package/version
и не содержит явных backup/dataExtractionRules. Debug overlay добавляет INTERNET.

| Параметр | Подтверждено |
|---|---|
| applicationId / namespace | `com.dauletserikson.autoelectrician` |
| pubspec | `0.1.0-rc.1+2` |
| versionName / versionCode текущих debug и release APK | `0.1.0-rc.1` / `2` (aapt) |
| Передача версии | `flutter.versionName` / `flutter.versionCode` |
| minSdk / targetSdk / compileSdk APK | 24 / 36 / 36 |
| SDK tools аудита | Build Tools 36.0.0, JBR keytool/jarsigner 25 |
| Flutter / Dart | 3.47.5 / 3.13.4 |

Новый build не выполнялся. Хэш текущего release APK совпал с исходным RC1,
а debug APK — более поздний существующий build +2. Его нельзя выдавать за APK,
который сейчас установлен на телефоне. Android сравнивает числовой versionCode;
для будущих публикаций нужно его увеличивать, не ориентироваться на суффикс rc
([versioning](https://developer.android.com/studio/publish/versioning)).

## 4. Подтверждённые сертификаты

Проверка APK: `apksigner verify --verbose --print-certs`; метаданные: `aapt dump badging`.
Во всех APK один signer; v2=true, v1/v3/v3.1/v4=false, SourceStamp=false.
Все APK успешно верифицированы. Отсутствие v1 при minSdk24 не является провалом
проверки. См. [apksigner](https://developer.android.com/tools/apksigner).

| Артефакт | Версия | Результат |
|---|---|---|
| `build/app/outputs/flutter-apk/app-debug.apk` | +2 | Общий debug certificate, v2 valid |
| `build/app/outputs/flutter-apk/app-release.apk` | RC1 +2 | Тот же, v2 valid |
| `%TEMP%/electrician-r19-phantom-368ea07-20261106/installed.apk` | 0.1.0 +1 | Тот же, v2 valid |
| `%TEMP%/electrician-r19-phantom-fix-c781ce5-20261106/installed-before.apk` | 0.1.0 +1 | Тот же, v2 valid |
| `%TEMP%/electrician-r19-rc1-65b7f9d-20261106/rc1-build-2.apk` | RC1 +2 | Тот же, v2 valid |
| В том же temp-каталоге `rc1-build-3.apk` | RC1 +2 | Тот же, v2 valid |
| `build/app/outputs/bundle/release/app-release.aab` | RC1, ранее собранный | Тот же certificate, JAR signature |
| Текущая установка Samsung | Не прочитана | NOT VERIFIED, устройство отсутствует |

Общий публичный сертификат:

```text
Subject = Issuer = C=US, O=Android, CN=Android Debug
SHA-256 = 72fe40666599647f40d946340a2926e05fbdaaf66fbce789c7d802793f1fe295
RSA 2048; certificate signature SHA256withRSA; serial 1
Valid from 2026-09-29 22:06:51 +05:00
Valid until 2056-09-21 22:06:51 +05:00
```

Срок и алгоритм прочитаны keytool из публичного PEM, извлечённого apksigner из
debug APK, и независимо из AAB через `keytool -printcert -jarfile`.
Keystore не открывался и не копировался, приватные ключи/пароли не читались.
Совпадение SHA-256 означает совпадение сертификата, включая его срок действия.
Будущий production-сертификат должен быть отдельным; действующий debug-сертификат
не следует переименовывать или регистрировать как production.

`jarsigner -verify` RC1 AAB повторно выполнен: exit 0, с предупреждениями
о self-signed/недоверенной цепочке, отсутствии timestamp, незащищённых POSIX
attributes и различии подписанности записей
через JarFile/JarInputStream. Эти ограничения также зафиксированы в историческом
RC1 audit; они не объявляются подтверждением готовности Google Play.
JBR native-access warnings apksigner не помешали верификации APK.

Хэши артефактов SHA-256 (не путать с fingerprint сертификата):

```text
debug APK:   e069bcdade5c2295ac93d4aca7a20660fb57d82c35651d76f1a50d1089dee83b
release APK: 5a6d303635d6b0000bbcae767113634b16c15b18f09110416e361b4feda02f5d
release AAB: 9a1ba4b06cf888e099ada51d4a1208dfbf73ea1084128ad038b688f24eebb1a9
```

## 5. Существующие ключи и секреты

| Область | Наличие и назначение |
|---|---|
| `%USERPROFILE%/.android/debug.keystore` | Есть, стандартный debug keystore; проверено только наличие |
| `.android/adbkey`, `adbkey.pub` | Есть; ADB authentication, не подпись приложения; не открывались |
| Production/upload keystore в R19 | Имена `*.jks`, `*.keystore` не найдены, включая ignored файлы |
| `key.properties`, `keystore.properties`, signing properties, `.env` в R19 | Не найдены |
| `%USERPROFILE%/.gradle/gradle.properties` | Отсутствует |
| Переменные процесса с SIGN/KEYSTORE/UPLOAD в имени | Не найдены; значения окружения не выводились |
| Tracked keystore/signing-secret filenames | Не найдены через git ls-files |
| `android/local.properties` | Есть, локальная SDK/Flutter конфигурация, не production signing |

Границы поиска: текущий worktree и названные стандартные локальные места.
Другие диски, worktree, password manager, пользовательские/машинные переменные,
не унаследованные процессом, GitHub secret values и Play Console не проверялись.
Поэтому вывод — «production keystore не обнаружен», а не «его нигде не существует».
Перед генерацией владелец должен подтвердить отсутствие прежнего production key.
`android/.gitignore` уже исключает key.properties, jks и keystore под android;
для будущего решения нужны также root ignore rules и внешнее хранение.

## 6. Обновления и сохранность прогресса

Android требует тот же applicationId, совместимый signing certificate или
валидный proof-of-rotation и подходящий versionCode
([правила обновления](https://developer.android.com/google/play/app-updates)).
Смена имени приложения/versionName или рост versionCode не обходят проверку ключа.

| Сценарий | Совместимость и данные |
|---|---|
| A. Debug → Debug тем же сертификатом | Обычное обновление возможно; +1 → +2 соответствует версиям. Требуется повторная сверка живого устройства и проверка сохранности, которой здесь не было |
| B. Debug → новый Production | Обычное обновление отвергается из-за подписи. Нельзя обещать сохранность через переустановку или обход флагами ADB |
| C. Production → Production тем же ключом | Обычный путь обновления с ростом code; дополнительно проверяются совместимость storage schema и результат после перезапуска |
| D. Play App Signing | Сравнивается сертификат доставленных Play APK, а не upload-сертификат AAB. Локальный APK может оказаться несовместимым |

Есть отдельное исключение: Android поддерживает контролируемую ротацию с lineage
([APK signature v3](https://source.android.com/docs/security/features/apksigning/v3)).
Это не простая замена сертификата: нужны старый и новый ключи, правильно подписанная
цепочка, тестирование API/инсталляторов. Для проекта minSdk24 единый переход со
свежим ключом на всех устройствах таким способом не гарантируется. Для Samsung
нельзя утверждать техническую невозможность ротации, но она НЕ ПРОВЕРЕНА и не
входит в рекомендуемый минимальный R19.4B.2. Debug lineage не создавался.

Фактическое хранение по исходникам:

- `ProgressService`: SharedPreferences `completed_lessons`, список завершённых ID.
  132 — размер курса, а не подтверждённое число завершённых уроков владельца.
- `PreferencesPracticeResultRepository`: `diagnostic_practice.result.dpXX`, JSON
  schemaVersion=1: scenarioId, passed, bestScore, completedAttempts,
  lastCompletedAt UTC, lastSubmissionId. Курс содержит 18 кейсов, но наличие всех
  18 результатов на телефоне сейчас не установлено.
- Черновики, ответы и журнал измерений в этом repository не сохраняются;
  нельзя обещать их восстановление из summary.

Данные находятся в sandbox приложения. Изменение applicationId создаёт другую
sandbox, автоматического переноса нет. Release обычно не debuggable: прежнее
чтение через run-as после обновления может перестать работать.
Auto Backup может включать preferences, но зависит от настроек, расписания,
транспорта и условий восстановления; это не подтверждённый способ смены подписи
([Android Auto Backup](https://developer.android.com/identity/data/autobackup)).
На облачную копию/adb backup как единственную защиту не полагаемся.

## 7. План переноса прогресса — отдельная задача, не реализован

1. Оставить исходную debug-установку рабочей. С согласия владельца прочитать её
   package/version/certificate и состав сохранённых результатов без изменения данных.
2. Спроектировать экспорт через приложение: версионированный JSON, app/course
   identifiers, completed lesson IDs и все существующие practice summaries,
   timestamp и checksum. Чувствительность файла объяснить владельцу; не публиковать.
3. Сохранить две независимые копии вне sandbox. Проверить parsing, количество ID,
   поля результатов и checksum. На тестовой установке доказать импорт/повторный
   импорт, restart persistence, обработку неизвестных ID и повреждённого файла.
4. Рассмотреть параллельный migration build с отдельным ID, чтобы исходное приложение
   оставалось доступным до проверки копии. Это требует отдельного решения о каналах
   и не означает изменение текущего applicationId в этом этапе.
5. При неизменном production ID и несовместимых ключах переход блокировать до
   доказанного восстановления и отдельного согласования владельцем операции,
   затрагивающей старую установку. Uninstall/pm clear не выполнять автоматически.

## 8. APK и Google Play App Signing

App signing key подписывает доставляемый APK. Upload key подтверждает загрузку
AAB в Play; AAB не устанавливается напрямую. Google хранит app signing key и
подписывает APK, созданные из bundle; upload key должен быть отдельным
([Android signing](https://developer.android.com/studio/publish/app-signing)).

| Вариант | Ключи, обновления, риск | Сложность / применимость |
|---|---|---|
| 1. Прямая раздача APK | Локальный production app signing key; все последующие APK подписываются им. Потеря ключа блокирует обычные обновления. С debug несовместим без отдельной миграции | Проще, подходит для текущего portfolio/sideload после устранения blockers; ответственность за backup целиком у владельца |
| 2. Play App Signing + AAB | Google app signing key, локальный отдельный upload key. Upload key можно сбросить через Play. Потеря доступа к аккаунту остаётся риском; debug автоматически не мигрирует | Сложнее: Console, verification, testing track, политики. Подходит при решении публиковать в Play |

Если нужны оба канала с одной signing identity, решение принимается ДО первой
публикации: собственный app signing key можно передать Play штатной защищённой
процедурой; либо использовать APK, подписанный Google и скачанный из Console.
Google-generated private key нельзя просто получить для локального signing.
APK, подписанный локальным upload key, не обязательно обновит Play-установку
([Play App Signing](https://support.google.com/googleplay/android-developer/answer/9842756)).

Потерянный/скомпрометированный upload key: новый key, экспорт только публичного
certificate PEM, запрос reset в Console; app signing identity пользователей не меняется.
App signing key upgrade — отдельная ограниченная процедура с зависимостью от
Android/API и канала, не произвольный reset и не замена потерянного self-managed key.
Условия Console нужно перепроверить на момент реализации. Console не открывалась,
аккаунт/приложение/секреты/релизы не создавались.

## 9. Рекомендуемая стратегия и хранение

Для текущего portfolio начать с отдельного локального production app signing key
для прямого APK, после решения вопроса миграции данных. Если Play выбран ближайшим
каналом, до создания ключа выбрать, нужна ли общая identity с sideload; затем
создать отдельный upload key. Не использовать debug key для production.

Предлагаемая конфигурация будущего этапа:

- `android/app/build.gradle.kts`: явная release signing config из внешнего
  properties-файла, путь через специально названную environment variable.
  Никакого автоматического fallback release → debug. Отсутствие/неполнота
  credentials должна блокировать release, но не обычные debug/test задачи.
- Debug остаётся отдельно. Будущий `.debug` applicationIdSuffix полезен для
  параллельной разработки, но требует отдельного согласования: существующая
  debug-установка использует production ID и сама не перенесётся.
- Keystore и properties за пределами Git/worktree, NTFS ACL только владельцу,
  шифрование диска. Пароли в password manager; не в tracked gradle.properties,
  shell history, командных аргументах, screenshots или logs.
- Две зашифрованные резервные копии ключа на независимых носителях, одна offline
  вне основного компьютера; пароль хранить отдельно. Сохранить alias, тип store,
  fingerprint, срок, предназначение и инструкцию восстановления. Проверить
  восстановление и подпись тестового артефакта до распространения.
- Play account: MFA и recovery codes вне компьютера; upload key отдельно от
  app signing key. GitHub Actions secrets сейчас не нужны и не создаются.

## 10. Конкретный план R19.4B.2 (не выполнен)

1. Владелец выбирает APK/Play/оба канала, подтверждает инвентарь прежних ключей,
   место хранения/backup и отдельный план переноса пользовательского прогресса.
2. После отдельного разрешения сгенерировать key интерактивно доверенным JDK,
   вне репозитория. Пример будущей команды, НЕ выполнена:

   ```text
   keytool -genkeypair -v -storetype PKCS12 -keystore <external-path>/app-signing.p12 -alias app-signing -keyalg RSA -keysize 4096 -validity 10000
   ```

   Пароль вводит владелец в prompt; не передавать через -storepass/-keypass.
   Срок должен покрывать долгую поддержку и требования выбранного канала.
   При Play отдельный upload key генерируется независимо, не копированием app key.
3. Проверить публичные сведения `keytool -list -v -keystore <external-path>`;
   подтвердить alias/fingerprint/срок, выполнить backup и проверку восстановления.
4. Изменить только `android/app/build.gradle.kts`, root `.gitignore`, при
   необходимости `android/.gitignore` (включая `*.p12`); добавить безопасный properties example
   без значений секретов и инструкцию `docs/verification/` или README.
   Внешние properties содержат storeFile/storePassword/keyAlias/keyPassword.
   Workflow, dependencies, manifest, applicationId и версия не требуют изменения
   для самого подключения signing. Выбор нового build number — отдельный release шаг.
5. Проверить debug/analyze/test без signing secrets и предсказуемый отказ release
   без них. Не включать секреты в Git diff/логи.
6. Будущие команды сборки после конфигурации:

   ```text
   flutter analyze
   flutter test
   flutter build apk --release
   flutter build appbundle --release
   apksigner verify --verbose --print-certs build/app/outputs/flutter-apk/app-release.apk
   keytool -printcert -jarfile build/app/outputs/bundle/release/app-release.aab
   jarsigner -verify -verbose -certs build/app/outputs/bundle/release/app-release.aab
   aapt dump badging build/app/outputs/flutter-apk/app-release.apk
   ```

   Проверить APK fingerprint против ожидаемого app signing certificate; для AAB
   при Play — upload certificate. Дополнительно bundletool validate, package/code,
   отсутствие debuggable, secret scan и hash артефактов.
7. Обновления проверить на отдельном тестовом устройстве/профиле с заранее
   сохранёнными данными: production N → N+1 тем же ключом, сверка всех ID и practice
   summaries до/после/restart; отрицательный тест чужого ключа должен оставить
   старую установку нетронутой. Play тестировать через обычный internal testing
   track и проверять сертификат доставленного APK;
   [Internal App Sharing](https://support.google.com/googleplay/android-developer/answer/9844679)
   переподписывает артефакты отдельным тестовым ключом, поэтому не доказывает
   совместимость production identity.
8. Для Samsung — повторный read-only preflight и отдельное разрешение на установку
   только после разрешения migration blocker. Данный аудит не разрешает установку.

STOP: неожиданный fingerprint/alias/срок, утрата старого ключа, нет проверенного
backup/restore прогресса или ключей, секрет в diff/log, release fallback на debug,
невыбранная identity каналов, неуспешный тест/update, несовпадение package/code,
посторонние изменения, запрос удаления/очистки данных как обхода ошибки подписи.

## 11. Verification и ограничения

| Проверка текущего прохода | Результат |
|---|---|
| `dart format lib test` | 143 файла, 0 изменений, exit 0 |
| `flutter analyze` | No issues found!, exit 0 |
| `flutter test` | 1467 PASS, All tests passed!, exit 0 (3:39) |
| `git diff --check` | exit 0 |
| Шесть APK / сертификат AAB | Проверены штатными tools, описанные выше ограничения сохранены |
| Samsung | NOT VERIFIED, adb devices пустой |

Flutter tools изменили только EOL четырёх generated desktop registrants;
содержимое сверено с HEAD с нормализацией CRLF/LF, исходные checkout EOL восстановлены.
Посторонних изменений не было. Логи analyze/test и AAB verify сохранены вне Git
в `%TEMP%/electrician-signing-*.log`. Публичный PEM сертификата также вне Git;
он извлечён из APK и не содержит приватного ключа.
Новых regression tests не добавлено: изменяется только этот документ.
APK/AAB не пересобирались, не подписывались заново и не публиковались.
Build-каталоги и существующие артефакты не очищались и не удалялись.

Не проверены: текущий Samsung, фактическое обновление debug → release,
production certificate, backup/recovery keys, Play Console enrollment,
экспорт/импорт и ротация. Сохранённые APK — исторические данные, не снимок телефона
на дату аудита. Отсутствие production key вне указанных мест не доказано.

## 12. Release blockers

Production signing и безопасный переход существующей установки остаются открыты.
Предыдущие RC1 blockers (локальные пути в артефактах, независимая воспроизводимость,
physical release/update/accessibility/16KB runtime QA, профильное ревью содержания)
этим аудитом не закрываются. Исторический RC1 report не переписан.

Изменения ограничены `docs/verification/R19_ANDROID_SIGNING_AUDIT.md`.
Допускается один локальный docs commit с сообщением
`docs(release): audit Android signing and update compatibility`.
Push/merge/rebase/reset/clean/tag/Release, установка APK и изменение настроек
телефона не выполнялись. **STOP после R19.4B.1.**
