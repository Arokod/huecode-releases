<p align="center"><img src="./icon.png" alt="Huecode" width="100"></p>

# Huecode

**Код пишут они. Краснеешь ты.**

Claude Code, Codex и другие агенты в одном окне. Подключите свою подписку или API-ключ, выберите проект и проверяйте изменения перед коммитом.

[Сайт](https://huecode.ru/) · [Документация](https://huecode.dev/docs/) · [Кабинет](https://huecode.dev/) · [Скачать установщики](https://github.com/Arokod/huecode-releases/releases) · [Сообщить об ошибке](https://github.com/Arokod/huecode-releases/issues/new/choose) · [Telegram](https://t.me/huecoderu)

[Версия 0.1.3 для Windows](https://github.com/Arokod/huecode-releases/releases/tag/v0.1.3) и [0.1.2 для macOS и Linux](https://github.com/Arokod/huecode-releases/releases/tag/v0.1.2) доступны без аккаунта GitHub. Исходники приложения хранятся в отдельном закрытом репозитории.

## Какой файл выбрать

| Система | Установщик |
| --- | --- |
| Windows 10 и 11 на Intel и AMD | [Скачать установщик Windows](https://github.com/Arokod/huecode-releases/releases/download/v0.1.3/Huecode-0.1.3-installer.exe) |
| macOS на Apple Silicon | [Скачать arm64.dmg](https://github.com/Arokod/huecode-releases/releases/download/v0.1.2/Huecode-0.1.2-arm64.dmg) |
| macOS на Intel | [Скачать x64.dmg](https://github.com/Arokod/huecode-releases/releases/download/v0.1.2/Huecode-0.1.2-x64.dmg) |
| Ubuntu и Debian на Intel и AMD | [Скачать x64.deb](https://github.com/Arokod/huecode-releases/releases/download/v0.1.2/Huecode-0.1.2-x64.deb) |
| Другие дистрибутивы Linux на Intel и AMD | [Скачать x64.AppImage](https://github.com/Arokod/huecode-releases/releases/download/v0.1.2/Huecode-0.1.2-x64.AppImage) |

Перед установкой сравните SHA-256 файла с указанной в релизе. В Windows используйте `Get-FileHash`, в macOS — `shasum -a 256`, в Linux — `sha256sum`. Первые тестовые сборки не подписаны коммерческими сертификатами. Проверка ОС может заблокировать запуск. Не отключайте системную защиту.

Для macOS перенесите приложение из открытого образа в «Программы». В Linux для AppImage дайте файлу право на запуск в свойствах. В Windows для перехода с 0.1.0 или 0.1.1 сохраните работу, закройте приложение и запустите **Huecode-0.1.3-installer.exe**. В версии 0.1.2 на Windows откройте **Настройки → О приложении**, скачайте обновление и перезапустите Huecode. Файлы latest.yml, .blockmap и второй EXE для обычной установки скачивать не нужно.

## Перенос чатов в Windows

В версии 0.1.3 откройте **Настройки → Проекты**. Выберите «Перенести из Codex» или «Объединить чаты» для общей истории Claude Code и Codex. Если агенты работали в одной локальной папке, их диалоги появятся в одном проекте. Каждый чат открывается отдельно. [Что входит в перенос](https://github.com/Arokod/huecode-releases/releases/tag/v0.1.3).

## Первый проект

1. Откройте папку с проектом. Для эксперимента подойдёт отдельная тестовая папка.
2. В настройках провайдеров выберите Codex или Claude Code. Используйте установку агента и вход в аккаунт, либо подключите существующий CLI. Оплата у провайдера идёт по вашему тарифу.
3. Для Aroken AI создайте отдельный ключ на [платформе Aroken](https://platform.aroken.ru/ai/keys). В Huecode выберите «Добавить провайдера» → «Aroken AI». [Как подключить](https://huecode.dev/docs/#aroken)
4. Для своего API выберите локальный экземпляр OpenCode и раздел «Свой API через OpenCode». Нужен установленный OpenCode. Укажите базовый URL, ID модели и ключ. Поддерживаются серверы в формате OpenAI Chat Completions. Для Ollama или LM Studio на этом компьютере ключ можно не заполнять.
5. Сначала попросите агента объяснить устройство проекта без изменений. Перед разрешением на запись проверьте предлагаемые действия.

В настройках внешнего вида выберите тему «Графит», «Бумага» или «Стекло» и настройте акцентный цвет.

## Безопасность и обратная связь

Модели обрабатывают данные там, куда направлены ваши запросы. Подключайте только доверенные серверы. Не прикладывайте к Issues ключи, токены, содержимое приватных проектов или полные журналы. Укажите версию приложения, ОС и шаги воспроизведения.

[Лицензия MIT](LICENSE-MIT.txt) · [Уведомления о сторонних компонентах](THIRD-PARTY-NOTICES.txt)
