# Certificate Pinning

Certificate pinning сужает набор публичных ключей, которые приложение принимает для сервера помимо стандартной проверки платформы. Он может снизить отдельные риски, связанные с certificate authorities, но усложняет развертывание, восстановление, тестирование и rotation. Pinning - это дополнительное ограничение после обычной TLS validation, а не обязательная настройка каждого Android-приложения.

## Какую задачу решает pinning

Стандартный TLS принимает корректную certificate chain, ведущую к любому trust anchor, разрешенному приложением. Pinning добавляет дополнительное требование для конкретного host: хотя бы один сертификат в уже проверенной peer chain должен содержать ожидаемый public key. Это может снизить риск ошибочно или злонамеренно выпущенного сертификата или неожиданно доверенного CA.

Pinning не заменяет chain validation и hostname verification. OkHttp проверяет pins после успешного TLS handshake, поэтому pinned self-signed certificate всё равно будет отклонен, если trust manager не принимает его цепочку. Pinning также не защищает полностью скомпрометированный client runtime, не исправляет backend authorization и не возвращает утекшие tokens.

## Certificate pinning и public-key pinning

Приложение концептуально может закрепить точный сертификат или его public key. Pin точного сертификата меняется при каждой его замене, даже если новый сертификат использует прежний ключ. Public-key pinning хранит хеш Subject Public Key Info (SPKI) сертификата, поэтому обновленный сертификат может продолжить соответствовать pin при сохранении ключа.

OkHttp `CertificatePinner` использует SPKI hashes. Это упрощает обновление сертификата, если public key остается прежним, однако бесконечное повторное использование ключа увеличивает ущерб от его компрометации. Команде всё равно необходимы заранее продуманная rotation и backup pins. Browser HPKP - устаревший web-механизм; конфигурация OkHttp на уровне приложения имеет другие ограничения развертывания и восстановления, хотя формат хеша связан с HPKP.

## OkHttp `CertificatePinner`

```kotlin
val certificatePinner = CertificatePinner.Builder()
    .add(
        "api.example.com",
        "sha256/PRIMARY_PIN",
        "sha256/BACKUP_PIN",
    )
    .build()

val client = OkHttpClient.Builder()
    .certificatePinner(certificatePinner)
    .build()
```

Placeholder values нужно заменить на Base64-encoded SHA-256 hashes от SPKI сертификатов. Pins - это конфигурация, а не секреты. Точный pattern соответствует одному hostname. У wildcard patterns строгие правила для крайнего левого label, поэтому нужно явно настроить и проверить каждый production hostname, а не предполагать, что pattern его охватывает.

Получайте pins по документированной OkHttp процедуре в доверенной сети, а затем сверяйте выбранные ключи с владельцем инфраструктуры. Механическое копирование всех hashes из failure message без понимания leaf, intermediate, ownership и rotation policy создает хрупкую или слишком широкую конфигурацию.

## Резервные pins

Надежная политика обычно принимает как минимум primary и backup pin. Резервный pin должен соответствовать отдельному ключу, который команда контролирует независимо от основного, безопасно хранит и при необходимости может использовать для получения сертификата и развертывания на сервере. Hash без доступа к соответствующему private key и issuance path не является рабочим backup.

Закрепление каждого сертификата в текущей цепочке не гарантирует надежность. Intermediates могут быть общими, меняться по решению CA или находиться вне контроля приложения. Нужно явно определить, какими ключами владеет организация и какие изменения инфраструктуры может пережить версия приложения.

## Ротация сертификатов

Безопасная rotation использует пересекающийся rollout:

1. Создать и защитить новый ключ, получить его pin.
2. Выпустить версию приложения, принимающую старый и новый pins.
3. Дождаться, пока новую версию установит достаточная доля пользователей, с учетом поддерживаемых старых версий.
4. Развернуть новый server certificate и key.
5. Проверить production-трафик и совместимость со старыми версиями приложения.
6. Удалить устаревшие pins только в следующем release, когда это позволяет политика поддержки.

Server configuration меняется за минуты, но выпуск мобильного приложения требует review, а часть пользователей никогда не обновится. Поэтому самая старая поддерживаемая версия приложения тоже влияет на операции с сертификатами.

Прежде чем переводить сервер на новый ключ, убедитесь, что его pin принимают все ещё поддерживаемые версии приложения. Иначе сохраните для них совместимый серверный путь или явно прекратите их поддержку: ожидание обновления некоторой доли пользователей не защищает остальных.

## Истечение срока действия и стратегия восстановления

До включения pinning нужно подготовиться к истекшему сертификату, скомпрометированному ключу, ошибочному pin, экстренной миграции и постоянно устаревшим версиям приложения. Совпадение pin не делает истекший сертификат действительным. Ошибочный pin может привести к полной недоступности API, при которой приложение не достигнет даже сервиса доставки новой конфигурации.

Полезные меры включают независимо используемые backup pins, overlapping validity, поэтапное развертывание изменений в приложении и на сервере, monitoring и определенную minimum supported version. Альтернативный endpoint может использоваться для recovery только в том случае, если его identity и поведение заранее спроектированы и защищены. Загрузка произвольного replacement pin через уже недоверенное соединение уничтожает смысл pinning.

Для remote configuration возникает та же bootstrap-проблема. Она может выбирать среди pins или policies, уже аутентифицированных установленным приложением, но не может безопасно создать новый trust anchor после отказа всех pinned paths без отдельного authenticated recovery mechanism.

## Операционные риски

- Несовпадение pin может заблокировать весь API-трафик для затронутых версий.
- CDN и сторонние services могут ротировать keys вне контроля мобильной команды.
- Server, infrastructure, security, QA и mobile release schedules должны быть согласованы.
- Старые версии приложения остаются у пользователей после того, как их pins должны были устареть.
- Изменения certificate и chain требуют monitoring, alerts, владельцев и проверенного runbook.

Не закрепляйте сторонние endpoints, если provider явно не поддерживает pinning и не гарантирует стабильный процесс rotation сертификатов. Сторона, меняющая сертификат, должна участвовать в lifecycle pins.

## Влияние на QA и инструменты перехвата трафика

Interception proxy предъявляет свою certificate chain, поэтому pinned production host обычно ее отклоняет, даже когда debug app доверяет proxy CA. Глобальное отключение pinning или пользовательский переключатель приводят к тому, что поведение production-сборки перестает быть предсказуемым.

Если нужна инспекция трафика, используйте отдельный контролируемый debug variant с отдельным созданием client или trust configuration. Release variants обязаны сохранять production pinning. Проверьте, что release-клиент сохраняет pins, не является debuggable и не доверяет proxy CA. Если политика также запрещает включать ресурс с этим CA в пакет, проверьте release-артефакт и используйте отдельные ресурсы для вариантов сборки.

При использовании declarative pins из Network Security Configuration Android не проверяет их для цепочек, которым доверяет через `debug-overrides`. Это не отключает отдельно настроенный OkHttp `CertificatePinner`.

## Тестирование pinning

| Сценарий | Ожидаемый результат | Типичный уровень |
| --- | --- | --- |
| Корректный primary pin | Соединение успешно | Integration |
| Корректный backup pin | Соединение успешно | Integration или staging |
| Доверенная цепочка с unpinned key | Pinning failure | Integration |
| Некорректная certificate chain | TLS failure до проверки pin | Integration |
| Hostname mismatch | TLS failure до проверки pin | Integration |
| Старый и новый pins во время rotation | Оба варианта развертывания работают | Staging |
| Release variant | Production pin policy присутствует | Build/integration |
| Debug proxy | Работает только с ожидаемой debug policy | Manual/integration |
| Поддерживаемая старая версия | Поведение соответствует rotation plan | Staging/device matrix |

Unit tests могут проверять выбор конфигурации и host-pattern logic. Для реального TLS, chain building, proxy и rotation нужны integration tests или staging infrastructure.

## Когда pinning оправдан

Pinning может быть оправдан для ценных финансовых или identity operations, явного regulatory или enterprise requirement, либо конкретной threat model, где сокращение доверия CA дает заметную пользу. Лучшие кандидаты используют контролируемую first-party infrastructure и уже имеют зрелые key management, monitoring, staged rollout и emergency recovery.

Решение должно называть атакующего, защищаемый asset, допустимый availability risk и команды, отвечающие за будущую rotation. Формулировка «больше безопасности» не является достаточным требованием.

## Когда достаточно стандартного TLS

Стандартный platform TLS часто предпочтительнее при обычном риске приложения, сторонней или CDN-managed infrastructure, отсутствии возможности согласовать certificate rotation и в продуктах, где риск outage превышает пользу от дополнительного ограничения доверия. Корректные chain validation, hostname verification, cleartext blocking, dependency maintenance и backend authorization остаются надежной базой.

## Связанные темы { data-search-exclude }

- [HTTPS, TLS и сертификаты](https-tls-certificates.md)
- [Основы безопасности Android](index.md)
- [Retrofit / OkHttp](../networking/retrofit-okhttp.md)
- [Network Inspection](../tools/network-inspection.md)
- [Android Network Security Configuration](https://developer.android.com/privacy-and-security/security-config)
