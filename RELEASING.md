# リリース手順

## 通常リリース

1. PR を main にマージ
2. GitHub 上で手動リリースを作成
   - タグ: `v2.x.x`（例: `v2.1.0`）
   - **"Generate release notes"** ボタンでリリースノートを自動生成
3. Actions タブから **Update Floating Tag** を手動実行
   - `target`: 作成したタグ（例: `v2.1.0`）
   - `major_version`: `v2`

これで `jksy/setup-imagemagick@v2` を使っているユーザーに最新版が届く。

`v1.x.x` を出すとき（v1 系の修正）は `major_version: v1` を選ぶ。

## リリースが要るかどうか

利用者が実行するのは、タグが指すコミットの `action.yml` と、そこから呼ばれる `install.sh` だけ。
前回のリリース以降にこれらが変わっていなければ、リリースは出さない。

- `.github/` 配下や `renovate.json` だけの変更（CI・テスト・lint、Renovate による CI 側の依存更新）は利用者の動作に影響しないので、リリースしない。見送った変更は、次のリリースの自動生成ノートにまとめて載る。
- README などドキュメントだけの変更も動作には影響しないので、それだけのためにリリースしなくてよい。
- ImageMagick のインストーラは、`install.sh` が実行時に `jksy/imagemagick-build` の該当バージョンのタグから取ってくる。上流が更新されても、こちらをリリースする必要はない。
- 判断は PR のラベルではなく、前回のタグからの差分にどのファイルが含まれるかで行う。labeler は `.github/` に触れた PR に `github_actions` を付けるので、`install.sh` も変えた PR が CI だけの変更に見えることがある。
- この前提が変わったら見直す。たとえば `action.yml` が `.github/` 配下のファイルを使うようになったときや、`uses:` で外部のアクションを呼ぶようになったとき。後者の更新は Renovate が `dependencies` ラベルで出すので、リリースの対象になる。

## PR のラベル

リリースノートは PR のラベルで分類される（`.github/release.yml`、上から最初に一致した分類に入る）。
変更の種類はファイルからは判別できないので、**PR を作るときに種別ラベルを 1 つ手で付ける**。

| 分類 | ラベル | 付け方 |
|---|---|---|
| Breaking Changes | `breaking change` | 手で付ける（major） |
| New Features | `enhancement` | 手で付ける（minor） |
| Bug Fixes | `bug` | 手で付ける（patch） |
| Security | `security` | 手で付ける |
| Documentation | `documentation` | labeler（`**/*.md`） |
| Dependencies | `dependencies` | Renovate（action の実行に関わる依存） |
| CI | `github_actions` | labeler（`.github/**`、`renovate.json`）、Renovate（`.github/` 配下の依存） |

ドキュメントだけ・CI だけの PR は labeler が付けるラベルで足りる。

## ロールバック

問題が発生した場合は **Update Floating Tag** を再実行し、一つ前のタグを指定する。

- `target`: 戻したいタグ（例: `v2.0.0`）
- `major_version`: `v2`

## バージョニングルール

[Conventional Commits](https://www.conventionalcommits.org/) に従ってコミットメッセージを書き、それに基づいてバージョンを決定する。

| コミット | バージョン |
|---|---|
| `fix:` | patch（例: 1.1.2 → 1.1.3）|
| `feat:` | minor（例: 1.1.2 → 1.2.0）|
| `BREAKING CHANGE:` | major（例: 1.1.2 → 2.0.0）|

メジャーバージョンを上げたときは、`update-floating-tag.yml` の `major_version` の選択肢に新しいメジャー（例: `v3`）を足す。
