# teaching-skills

授業用教材・演習手順書の作成とレビューに使う Agent Skills を公開しています。

## インストール

GitHub CLI 2.90.0 以降で、内容を確認してから対象リポジトリへインストールします。

```shell
gh skill preview work-motonaga/teaching-skills teaching-material-writing
gh skill install work-motonaga/teaching-skills teaching-material-writing

gh skill preview work-motonaga/teaching-skills jujutsu
gh skill install work-motonaga/teaching-skills jujutsu
```

## スキル一覧

- **teaching-material-writing**：Quarto Markdown による授業用テキスト、環境構築・操作手順書、演習教材の作成・改訂・レビューを支援します。
- **jujutsu**：revset、conflict、bookmark、履歴の書き換えや復旧、リモートとの同期、PR の作成など、複雑な Jujutsu 操作を支援します。

## ライセンス

MIT License。詳細は [LICENSE](./LICENSE) を参照してください。
