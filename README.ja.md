# Conversation Core

[English](README.md)

AIとの会話で生まれたやり取りのパターンを、人が確認してから別の環境へ引き継ぐための実験的な形式と参照実装です。たとえば、話題に合った冗談の拾い方、真面目な話への切り替え方、誤解したときの訂正の仕方を候補として記録します。

**移行先が同じ振る舞いをすることや、人格・事実記憶の継続を保証するものではありません。** 現行の抽出器は合成例に含まれる明示的な目印を読み取り、モデルや外部APIを呼び出しません。

## 合成例を再現する

Node.js 22 以降が必要です。リポジトリ直下で実行します。

```sh
npm ci
npm run check
node dist/cli.js extract fixtures/synthetic/conversation.json --output conversation_core.json
node dist/cli.js validate conversation_core.json
node dist/cli.js inspect conversation_core.json
```

想定結果：ビルド・テスト・検証が終了コード 0 で完了し、抽出結果を確認できます。この試験が確かめるのは、同梱の合成入力を処理し、スキーマに沿った出力を作れることまでです。

## 結果を共有する

GitHubの [Issues](https://github.com/shironenana-ops/conversation-core/issues) から「合成例の再現結果 / Synthetic reproduction」を選び、コミットSHA、OS、Node.jsの版、結果を教えてください。成功・失敗どちらも歓迎です。実際の会話ログ、個人情報、秘密鍵、内部URLは添付しないでください。

`main` のCIでは、合成例の検証後、抽出したJSON・検証ログ・コミット情報をActionsの成果物にまとめます。PRでも同じ合成例を検証しますが、成果物のアップロードは行いません。下書きのレビュー、マージ、Release公開は自動化しません。

[限界](LIMITATIONS.md) · [プライバシー](PRIVACY.md) · [参加方法](CONTRIBUTING.md) · [Apache-2.0](LICENSE)
