---
name: jujutsu
description: 複雑な revset、conflict、bookmark、履歴の書き換えや復旧、リモートとの同期、PR の作成など、単純ではない Jujutsu 操作に関する、このリポジトリ固有の手順。
---

# Jujutsu の操作

常時適用する方針は `AGENTS.md` を正とする。この Skill では、その規則を操作時に参照しやすいよう再掲し、標準的な Jujutsu の挙動からは導けないリポジトリ固有の手順をまとめる。使用時には `.agents/skills/jujutsu/jujutsu-rules.md` の詳細な運用ルールも必ず確認すること。

## この Skill を使用する場面

- 単純ではない revset の記述や評価
- conflict の解消
- bookmark の作成、移動、追跡、追跡解除、削除
- rebase、squash、restore、abandon、undo、操作の復元
- diff エディタを使わない change の分割
- stale working copy や immutable revision のエラーへの対処
- fetch、push、PR の作成

通常の状態確認や一般的な作業の開始では、この Skill は必要ない。`AGENTS.md` に従うこと。

## 常時適用するルール

- バージョン管理には `jj` を使い、用語とコマンドも `jj` に統一する。`settings.json` で禁止されているため `git` コマンドを直接実行せず、`jj git ...` と `gh` のみ使用できる。
- 作業開始時に `jj status` を実行して working copy をスナップショットし、`@` の状態を確認する。この操作では `--ignore-working-copy` を付けない。`@` に description も diff もなければ再利用して `jj describe -m "<description>"` で説明を設定する。それ以外は `jj new -m "<description>"` で新しい change を作る。`jj new` 直後の空の change も再利用する。description は英語の Conventional Commits 形式にする。
- jj には staging、stash、「未保存の変更」はない。ファイルを保存すると working-copy commit（`@`）に含まれるため、変更を含めるかユーザーに確認しない。
- `jj diff`、`jj show`、`jj log -p` には必ず `--git --no-pager` を付ける。これにより追加・削除・リネーム・パーミッション変更を正確に確認できる。
- `--ignore-working-copy` は、working copy がスナップショット済みと確認できた後の読み取り専用操作に限る。`jj log`、`jj diff`、`jj bookmark list`、`jj evolog`、`jj op log` などの確認で使用できる。別プロセスとの操作ログ衝突を避けるために使うが、作業開始時やファイルを作成・編集・削除した直後には付けない。jj コマンドを実行せずスナップショットだけ行う場合は `jj util snapshot` を使う。
- 通常の状態確認では `jj log` のグラフを読む。値をプログラムから取得する場合は `--no-graph` と `-T` を付ける。

  ```bash
  jj log --ignore-working-copy --no-graph \
    -T 'change_id.short() ++ " " ++ description.first_line() ++ "\n"'
  ```

- `jj resolve`、`jj diffedit`、`jj arrange` は実行しない。`jj split` は fileset と `-m` を渡す非対話形式のみ使用できる。引数なし、`-i`、`--tool` の指定は禁止。安全な非対話操作で完了できない場合はユーザーに委ねる。
- `jj git push`、`jj bookmark delete`、`jj bookmark forget`、`jj bookmark track`、`jj bookmark untrack` は実行のたびにユーザー確認が必要なため、作業終盤にまとめる。
- `jj new`、`jj rebase`、`jj squash`、`jj restore`、`jj abandon` など履歴を変更する操作の後は `jj status` を実行し、conflict があれば解消してから作業を続ける。
- bookmark は branch ではなく `@` に追従しない。作業中に同期を取る必要はなく、実際に使う直前まで位置を動かさない。公開時以外は bookmark を移動しない。PR の target は特に指示がなければ `main` とし、stacked change を squash しない。

## リポジトリ固有の手順

### 自動フォーマット

`.codex/hooks.json` の Stop hook はタスク終了時に `jj fix` を実行する。複数の可変 change にまたがるファイルが遡及的にフォーマットされる場合がある。`jj diff` に意図しない整形差分が含まれていても、リポジトリの規則に適合していれば受け入れる。

### ファイル単位で change を分割する

```bash
jj split -m "<切り出す change の description>" <path>...
```

fileset によって diff エディタを、`-m` によって説明文エディタを開かずに分割する。hunk 単位の分割には対話エディタが必要なため、ユーザーに委ねること。

### conflict を解消する

conflict マーカーを直接編集して意図した最終内容にし、`jj status` で conflict が残っていないことを確認する。ファイルを保存すること自体が解消であり、`git add` 相当の操作は不要。

jj の conflict マーカーは Git のものとは異なる。`%%%%%%%` のブロックはベースからの差分を `-`/`+` の行で表し、`+++++++` のブロックはもう一方の内容をそのまま表す。

### 公開する revision に bookmark を配置する

ユーザーから push または PR 作成を依頼された場合に限り bookmark を配置する。`@` が公開対象とは限らず、`jj new` の直後なら description のない空の change である。description のない change の push は拒否されるため、`@` の祖先から diff と description の両方を持つ最新の revision を特定し、出力を確認してから配置する。

```bash
jj log --ignore-working-copy --no-graph \
  -r 'heads(::@ & ~empty() & ~description(exact:""))' \
  -T 'change_id.short() ++ " " ++ description.first_line() ++ "\n"'

jj bookmark create <name> -r 'heads(::@ & ~empty() & ~description(exact:""))'
jj bookmark move <name> --to 'heads(::@ & ~empty() & ~description(exact:""))'
jj status
```

`--ignore-working-copy` はスナップショット済みと確認できた後に限る。新しい bookmark には `create`、既存の bookmark には `move` を使う。`jj bookmark advance` は `revsets.bookmark-advance-to` の設定から着地点を選ぶため使わず、呼び出し箇所で対象 revision を明示する。

### リモートおよび PR のワークフロー

remote bookmark が未追跡なら `jj bookmark track <name>@origin` で追跡する。local と remote が一致していれば push は不要。PR タイトルは Conventional Commits 形式で明示し、本文は日本語で書く。

```bash
jj git fetch
jj log --ignore-working-copy
jj bookmark list --all --ignore-working-copy
jj git push -b <name>
gh pr create --base main --head <name> --title "<type>: <summary>" --body "<body>"
```

bookmark の状態を確認してから必要な場合のみ配置・追跡し、push すること。確認が必要な操作は常時適用ルールに従い、作業終盤にまとめる。

PR タイトルは bookmark の先頭 change の description から導き、`--title` で明示する。`gh` の自動生成タイトルに任せない。

### 復旧とトラブルシューティング

`jj undo`、`jj op restore`、`jj restore`、`jj abandon` の前に、影響を受ける操作または revision が意図した対象と正確に一致することを確認する。対象を推測したままユーザーの作業を破棄・書き換えない。

**stale working copy** — 同じリポジトリでの並行作業や外部ツールによる変更で起こる。`jj workspace update-stale` を実行し、続けて `jj status` で確認する。

**immutable revision** — immutability を迂回しない。対象 revision を確認し、意図した可変 change を選んで操作をやり直す。
