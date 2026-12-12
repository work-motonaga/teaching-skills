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

## AGENTS.md テンプレート

```markdown
# AGENTS.md

## 出力ルール

- 日本語で回答
- コメントは日本語

## 作業ルール

- バージョン管理は `.agents/skills/jujutsu` を使用すること。
- 教材の作成は `.agents/skills/teaching-material-writing` を使用すること。

### Quarto 出力について

- 原則、人間が PDF 出力するので、AI は PDF 出力を指示しないこと。
- 実行したとしても、コマンド実行時間が長いので、少なくとも90秒は待機すること。
- PDFを生成せずに XeTeX の組版を検証する場合は、次の手順を使う。
  - `quarto render textbook.qmd --to pdf --pdf-engine-opt=-no-pdf --output-dir "$env:TEMP\quarto-xetex-check"` で、PDF用の設定を含む LaTeX ファイルを生成する。
  - Quarto は PDF が生成されないため終了コード1を返すことがある。
    `textbook.log` に `Output written on ... .xdv` があれば、XeTeX の組版は完了している。
  - 終了コードで確認するには、生成した `textbook.tex` を XeTeX に直接渡す。
    PDFは生成せず、XDV と一時ファイルは `%TEMP%` に出力する。

    ```powershell
    xelatex -no-pdf -interaction=nonstopmode -halt-on-error -output-directory "$env:TEMP\quarto-xetex-check" textbook.tex
    ```
```

## ライセンス

MIT License。詳細は [LICENSE](./LICENSE) を参照してください。
