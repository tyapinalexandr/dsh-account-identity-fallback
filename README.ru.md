# @tyapinalexandr/dsh-account-identity-fallback

[English](README.md) | Русский | [中文](README.zh.md)

Показывает имя и аватар аккаунта DeepSeek, когда платформа не отдаёт профиль,
и позволяет задать их в интерфейсе DSH.

## Что делает

Аккаунт показывает стандартную иконку и «Signed in to DeepSeek», когда
`platform.deepseek.com/auth-api/v0/users/current` блокируется (AWS WAF challenge
/ CloudFront 403). Плагин оборачивает сервис `deepseekAccount`: успешное чтение
профиля кешируется, неуспешное — отвечает из кеша или из настроек плагина.
Антибот-защиту он не обходит; баланс, вход/выход и вызовы моделей не
затрагиваются.

## Установка

**Plugins → Add plugin** → `@tyapinalexandr/dsh-account-identity-fallback` →
**Install** → **Enable now**.

```sh
dsh plugin --profile <профиль> add @tyapinalexandr/dsh-account-identity-fallback
```

После установки или обновления один раз перезагрузите страницу Harness, чтобы
загрузилась браузерная часть.

## Настройка

**Plugins → Installed plugins** → страница плагина: заполните нужные поля —

- **Имя в аккаунте** — показывается в меню аккаунта и настройках;
- **Контакт** (необязательно) — показывается под именем в Settings → Account
  вместо встроенной заглушки «Детали аккаунта пока недоступны.»;
- **Аватар** — ссылка или локальный файл: он уменьшается и сохраняется в
  `$DSH_HOME/account-identity-fallback/avatars`, а в профиле остаётся короткая
  ссылка `dsh-file:`;
- **ID аккаунта** (необязательно) — для предзаполнения формы Feedback.

затем **Сохранить**. Сохранённые поля применяются сразу, без перезапуска, и
имеют приоритет над кешем; пустые поля используют кеш.

Те же поля можно задать в `cordis.patch.yml` профиля (`name`, `contact`,
`avatarUrl`, `id`).

## Кеш

`$DSH_HOME/cache/account-identity-fallback/profile-cache.json` (по умолчанию
`~/.dsh/cache/...`). Удалите файл, чтобы вернуться к значениям из настроек.

Файлы загруженных аватаров: `$DSH_HOME/account-identity-fallback/avatars/`.

## Удаление

**Plugins → Remove** или:

```sh
dsh plugin --profile <профиль> remove @tyapinalexandr/dsh-account-identity-fallback
```

## Лицензия

MIT. Copyright (c) 2026 tyapinalexandr.
