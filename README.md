<p align="center"><img src="./icon.png" alt="Huecode" width="100"></p>

# Huecode

**Код пишут они. Краснеешь ты.**

Claude Code, Codex и другие агенты в одном окне. Подключите свою подписку или API-ключ, выберите проект и проверяйте изменения перед коммитом.

[Скачать установщики](https://github.com/Arokod/huecode-releases/releases) · [Сообщить об ошибке](https://github.com/Arokod/huecode-releases/issues/new/choose) · [Предложить улучшение](https://github.com/Arokod/huecode-releases/issues/new/choose)

[Тестовая версия 0.1.0](https://github.com/Arokod/huecode-releases/releases/tag/v0.1.0) доступна для скачивания без аккаунта GitHub. Исходники приложения хранятся в отдельном закрытом репозитории.

## Какой файл выбрать

| Система | Установщик |
| --- | --- |
| Windows 10 и 11 на Intel и AMD | [Скачать x64.exe](https://github.com/Arokod/huecode-releases/releases/download/v0.1.0/Huecode-0.1.0-x64.exe) |
| macOS на Apple Silicon | [Скачать arm64.dmg](https://github.com/Arokod/huecode-releases/releases/download/v0.1.0/Huecode-0.1.0-arm64.dmg) |
| macOS на Intel | [Скачать x64.dmg](https://github.com/Arokod/huecode-releases/releases/download/v0.1.0/Huecode-0.1.0-x64.dmg) |
| Ubuntu и Debian на Intel и AMD | [Скачать x64.deb](https://github.com/Arokod/huecode-releases/releases/download/v0.1.0/Huecode-0.1.0-x64.deb) |
| Другие дистрибутивы Linux на Intel и AMD | [Скачать x64.AppImage](https://github.com/Arokod/huecode-releases/releases/download/v0.1.0/Huecode-0.1.0-x64.AppImage) |

Перед установкой сравните SHA-256 файла с указанной в релизе. В Windows используйте `Get-FileHash`, в macOS — `shasum -a 256`, в Linux — `sha256sum`. Первые тестовые сборки не подписаны коммерческими сертификатами. Проверка ОС может заблокировать запуск. Не отключайте системную защиту.

Для macOS перенесите приложение из открытого образа в «Программы». В Linux для AppImage дайте файлу право на запуск в свойствах. Для Windows запустите установщик.

## Первый проект

1. Откройте папку с проектом. Для эксперимента подойдёт отдельная тестовая папка.
2. В настройках провайдеров выберите Codex или Claude Code. Используйте установку агента и вход в аккаунт, либо подключите существующий CLI. Оплата у провайдера идёт по вашему тарифу.
3. Для своего API выберите локальный экземпляр OpenCode и раздел «Свой API через OpenCode». Нужен установленный OpenCode. Укажите базовый URL, ID модели и ключ. Поддерживаются серверы в формате OpenAI Chat Completions. Для Ollama или LM Studio на этом компьютере ключ можно не заполнять.
4. Сначала попросите агента объяснить устройство проекта без изменений. Перед разрешением на запись проверьте предлагаемые действия.

В настройках внешнего вида можно переключаться между темами «Ретровейв» и «Стандартная».

## Безопасность и обратная связь

Модели обрабатывают данные там, куда направлены ваши запросы. Подключайте только доверенные серверы. Не прикладывайте к Issues ключи, токены, содержимое приватных проектов или полные журналы. Укажите версию приложения, ОС и шаги воспроизведения.

Huecode — независимый неофициальный проект на базе [исходного кода T3 Code](https://github.com/pingdotgg/t3code). T3 Tools, Inc. не разрабатывает, не поддерживает и не одобряет Huecode. [Лицензия исходной основы](LICENSE-T3.txt) и [уведомления о сторонних компонентах](THIRD-PARTY-NOTICES.txt).
