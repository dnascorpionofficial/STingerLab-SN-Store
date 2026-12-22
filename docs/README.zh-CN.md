# STingerLab-SN Store

[English](../README.md) | [العربية](README.ar.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Polski](README.pl.md) | [Português (Brasil)](README.pt-BR.md) | **简体中文**

📋 [已跟踪的发布](Tracked_Release.md)

`modules.json` 由 GitHub Actions 根据 `repos.txt` 生成。只需在应用中添加一次此链接：

`https://github.com/dnascorpionofficial/STingerLab-SN-Store`

## 添加模块

- `owner/name`
- `https://github.com/owner/name`
- `https://github.com/owner/name.git`
- 以上任意格式后面加上 `| Category`

## 贡献模块

想让模块出现在商店中？请提交 Pull Request。

1. Fork 本仓库。
2. 按上述任意格式在 `repos.txt` 中添加一行，例如 `owner/name | Category`。
3. 提交一个只修改 `repos.txt` 的 Pull Request。

合并后，GitHub Actions 会自动重新生成 `modules.json` 和图标。请勿手动编辑 `modules.json` 或 `icons/`。列表会自动编号和排序，因此你的那一行可以放在任意位置。

### 要求

- 模块位于公开的 GitHub 仓库中。
- 其最新发布（包含预发布，草稿会被跳过）附带模块 `.zip`。
- `module.prop` 位于该 zip 的根目录。
- 如果一个发布包含多个 zip，名称类似 source、src、symbols、mapping 或 sample 的会被跳过。
- 可选：在 zip 根目录放置 `icon.png`（或 `.jpg` / `.webp`，最大 1.5 MB），或在 `module.prop` 中设置 `icon=`，即可在商店中显示图标。

## 停止检查模块

- 在 `repos.txt` 中的链接前加上 `frozen - `，例如 `12. frozen - https://github.com/owner/name | Category`。商店会原样保留该模块，不再向 GitHub 查询它，因此在移除 `frozen` 之前，新版本、星标数和名称变更都不会被获取。尚未收录到商店的模块会先构建一次。
- GitHub 标记为已归档的仓库会在 `modules/tracked.json` 中自动加上 `archived - ` 并原样保留，但星标数仍会更新。只会检查仓库本身，因此如果取消归档，标签会被移除，模块会重新更新。请不要手动添加此标签，它始终以 GitHub 的状态为准。
- 编号会自动添加，所以只写 `frozen - owner/name` 即可。

## 每个发布包含多个 zip

如果一个发布包含多个 `.zip` 文件（arm64 / arm7、lite / stable 等），它们都会列在
`modules.json` 的 `assets` 下：

```json
"versions": [{
  "version": "v1.0",
  "versionCode": 100,
  "zipUrl": ".../module-arm64.zip",
  "assets": [
    { "name": "module-arm64.zip", "zipUrl": ".../module-arm64.zip", "size": 123, "sha256": "..." },
    { "name": "module-arm7.zip",  "zipUrl": ".../module-arm7.zip",  "size": 120, "sha256": "..." }
  ]
}]
```

`zipUrl`、`size` 和 `sha256` 仍然描述第一个 zip，因此旧版本的应用可以继续使用。
当 `assets` 中有多个条目时，应用会显示选择器。手写的仓库也可以使用相同的格式。
