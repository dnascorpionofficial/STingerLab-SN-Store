# STingerLab-SN Store

[English](../README.md) | [العربية](README.ar.md) | [Français](README.fr.md) | **日本語** | [Polski](README.pl.md) | [Português (Brasil)](README.pt-BR.md) | [简体中文](README.zh-CN.md)

📋 [追跡中のリリース](Tracked_Release.md)

`modules.json` は `repos.txt` から GitHub Actions によって生成されます。アプリに次のリンクを一度だけ追加してください:

`https://github.com/dnascorpionofficial/STingerLab-SN-Store`

## モジュールを追加

- `owner/name`
- `https://github.com/owner/name`
- `https://github.com/owner/name.git`
- 上記のいずれかの後ろに `| Category` を付ける

## モジュールを投稿する

ストアにモジュールを追加したい場合は、プルリクエストを送ってください。

1. このリポジトリをフォークします。
2. 上記のいずれかの形式で `repos.txt` に1行追加します（例: `owner/name | Category`）。
3. `repos.txt` のみを変更するプルリクエストを作成します。

マージされると、GitHub Actions が `modules.json` とアイコンを自動的に再生成します。`modules.json` や `icons/` を手動で編集しないでください。リストの番号付けと並べ替えは自動で行われるため、追加する行はどこに置いても構いません。

### 要件

- モジュールが公開 GitHub リポジトリにあること。
- 最新のリリース（プレリリースを含み、下書きは除外）にモジュールの `.zip` が添付されていること。
- その zip のルートに `module.prop` があること。
- リリースに複数の zip がある場合、名前が source、src、symbols、mapping、sample に似たものは除外されます。
- 任意: zip のルートに `icon.png`（または `.jpg` / `.webp`、1.5 MB まで）を入れるか、`module.prop` に `icon=` を指定すると、ストアにアイコンが表示されます。

## モジュールの確認を止める

- `repos.txt` のリンクの前に `frozen - ` を付けます（例: `12. frozen - https://github.com/owner/name | Category`）。ストアはモジュールをそのまま保持し、GitHub への問い合わせを行わなくなります。そのため `frozen` を外すまで、新しいリリース、スター数、名前の変更は反映されません。まだストアにないモジュールは、最初に一度だけビルドされます。
- GitHub でアーカイブされているリポジトリには、`modules/tracked.json` で自動的に `archived - ` が付き、そのまま保持されますが、スター数は引き続き更新されます。リポジトリ自体だけを確認するので、アーカイブが解除されるとタグは外れ、モジュールは再び更新されます。このタグは常に GitHub の状態に従うため、手動で付けないでください。
- 番号は自動で付くため、`frozen - owner/name` だけで構いません。

## リリースごとの複数の zip

リリースに複数の `.zip` ファイル（arm64 / arm7、lite / stable など）が含まれている場合、そのすべてが
`modules.json` の `assets` に一覧表示されます:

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

`zipUrl`、`size`、`sha256` は引き続き最初の zip を表すため、古いバージョンのアプリもそのまま動作します。
`assets` に複数のエントリがある場合、アプリは選択画面を表示します。手書きのリポジトリでも同じ形式を使えます。
