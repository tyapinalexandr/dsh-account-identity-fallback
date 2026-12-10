# @tyapinalexandr/dsh-account-identity-fallback

[English](README.md) | [Русский](README.ru.md) | 中文

当 Platform 的个人资料接口不可用时，仍显示 DeepSeek 账号的名称和头像，并在应用内编辑这两项。

## 它做什么

当 `platform.deepseek.com/auth-api/v0/users/current` 被拦住时（AWS WAF
challenge / CloudFront 403），账号界面会显示通用头像和 “Signed in to DeepSeek”。
插件包装 `deepseekAccount` 服务：成功读到的个人资料会缓存，读失败时则用这份缓存，
或用插件设置里保存的身份来回答。它不绕过机器人防护；余额、登录、登出和模型调用
都不改动。

## 安装

插件 → 添加插件 → `@tyapinalexandr/dsh-account-identity-fallback` →
安装 → 立即启用。

```sh
dsh plugin --profile <profile> add @tyapinalexandr/dsh-account-identity-fallback
```

安装或更新之后，把 Harness 页面重新加载一次，浏览器一侧才会载入。

## 配置

插件 → 已安装的插件 → 这个插件的页面，可以填写：

- **账号名称** — 显示在账号菜单和设置里；
- **联系方式**（可选） — 显示在设置 → 账号里名称的下方，用来代替内置占位
  “Account details are not available yet.”；
- **头像** — 图片 URL，或一个本地文件。文件会缩小并存放在
  `$DSH_HOME/account-identity-fallback/avatars`，个人资料里只保留一条短的
  `dsh-file:` 引用；
- **账号 id**（可选） — 用来预填反馈表单。

然后点 **保存**。保存的字段立刻生效，不用重启，并且优先于缓存的个人资料；空字段
用缓存里的值。

同样的字段也可以写在配置档的 `cordis.patch.yml` 里（`name`、`contact`、
`avatarUrl`、`id`）。

## 缓存

`$DSH_HOME/cache/account-identity-fallback/profile-cache.json`
（默认是 `~/.dsh/cache/...`）。删掉这个文件，就会退回到已配置的身份。

上传的头像文件在 `$DSH_HOME/account-identity-fallback/avatars/`。

## 卸载

插件 → 移除，或者：

```sh
dsh plugin --profile <profile> remove @tyapinalexandr/dsh-account-identity-fallback
```

## 许可

MIT。Copyright (c) 2026 tyapinalexandr。
