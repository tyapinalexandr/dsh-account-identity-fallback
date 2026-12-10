# @tyapinalexandr/dsh-account-identity-fallback

English | [Русский](README.ru.md) | [中文](README.zh.md)

Keeps the DeepSeek account name and avatar visible when the Platform profile
endpoint is unavailable, with an in-app editor for both.

## What it does

The account UI shows the generic avatar and "Signed in to DeepSeek" when
`platform.deepseek.com/auth-api/v0/users/current` is blocked (AWS WAF
challenge / CloudFront 403). The plugin wraps the `deepseekAccount` service: a
successful profile read is cached, and a failed read is answered from that
cache or from the identity saved in the plugin settings. It does not bypass bot
protection; balance, sign-in/out and model calls are untouched.

## Install

Plugins → Add plugin → `@tyapinalexandr/dsh-account-identity-fallback` →
Install → Enable now.

```sh
dsh plugin --profile <profile> add @tyapinalexandr/dsh-account-identity-fallback
```

After installing or updating, reload the Harness page once so the browser half
loads.

## Configure

Plugins → Installed plugins → the plugin's page: set any of

- **Account name** — shown in the account menu and Settings;
- **Contact** (optional) — shown under the name in Settings → Account instead of
  the built-in "Account details are not available yet." placeholder;
- **Avatar** — an image URL, or a local file that is downscaled and stored under
  `$DSH_HOME/account-identity-fallback/avatars`; the profile keeps only a short
  `dsh-file:` reference;
- **Account id** (optional) — used to prefill the Feedback form.

then **Save**. Saved fields apply immediately without a restart and take
priority over the cached profile; empty fields use the cached value.

The same fields can be set in the profile's `cordis.patch.yml` (`name`,
`contact`, `avatarUrl`, `id`).

## Cache

`$DSH_HOME/cache/account-identity-fallback/profile-cache.json`
(`~/.dsh/cache/...` by default). Delete it to fall back to the configured
identity.

Uploaded avatar files: `$DSH_HOME/account-identity-fallback/avatars/`.

## Uninstall

Plugins → Remove, or:

```sh
dsh plugin --profile <profile> remove @tyapinalexandr/dsh-account-identity-fallback
```

## License

MIT. Copyright (c) 2026 tyapinalexandr.
