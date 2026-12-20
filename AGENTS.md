# trysudo

## 仕様

公開仕様は [trysudo の仕様](docs/SPEC.md) を正とします。

## 実装と検証

- Go のビルドタグはファイルの先頭に置き、各ファイルの責務は `package` 宣言の直後に短く書きます。パッケージ全体の説明は宣言の直前に置きます。複雑な制御、並行処理、OS 固有の処理、終了コードなどには、その処理が必要な理由を書きます。
- 差分は `git diff --check` で確認します。Go の変更は `scripts/check.sh`、並行処理に関係する変更は `go test -race ./...` でも確認します。Go の変更があるブランチでは、終了時に hook も `scripts/check.sh` を実行します。OS 固有の変更は、対象の OS でテストするかクロスコンパイルし、どちらを行ったかを報告に書きます。
- PR では、最新コミットの CI（Ubuntu / Go 1.26、race / Ubuntu / Go 1.27、macOS / Go 1.27。Windows は対象外）を確認します。未実行・保留・失敗は成功に含めません。

## エージェント設定

仕事の進め方などの共通の指示、サブエージェントの役割、スキル、終了時の hook の本体は [sbx-kits](https://github.com/zaubermaerchen/sbx-kits) の `agent-config` で管理します。このリポジトリには複製を置かず、trysudo だけの決まりをこのファイルに、レビューで重視する点を `REVIEW.md` に書きます。
