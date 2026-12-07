---
name: release
description: アプリのバージョンを上げる。Issue 起票→ブランチ→バンプ→PR→(マージ後)タグ付けまで進める。
argument-hint: <major|minor|patch>(省略可)
---

上げ幅: $ARGUMENTS

ストアに出すバージョン(user-facing version)を上げる一連の作業を進める。
仕組みと規約の正は `docs/adr/0025`。配信の履歴と提出の手順は `docs/release/`(`docs/adr/0029`)。

GitHub の操作は GitHub MCP ツール(リポジトリ: `adelppi/chalo`)で行う。gh CLI が
インストールされていれば同等の gh コマンドでもよい。

## 手順

### 1. 上げ幅を決める

1. `git fetch origin main --tags` で最新化し、`git describe --tags --abbrev=0 origin/main`
   で直近のタグを確認する。
2. `git log --first-parent --oneline <直近タグ>..origin/main` で、前回のリリース以降に
   入った変更を読む。
3. 引数で上げ幅が指定されていればそれに従う。無ければ変更の内容から提案して確認する。
   - major: 使い方が変わる大きな作り替え
   - minor: 機能の追加・改善
   - patch: 不具合修正だけ

### 2. Issue 起票

- タイトル `[feat] アプリのバージョンを X.Y.Z に上げる`、ラベル `feature`。
- 本文に、直近タグ以降に入った変更を PR 番号付きで列挙し、この版で何を配信するかを示す。

### 3. ブランチとバンプ

1. 作業ツリーがクリーンなことを確認する。未コミットの変更があれば停止して確認する。
2. `git checkout main && git pull` で最新化し、
   `git checkout -b feat/<Issue番号>-bump-version-to-<x-y-z>` を切る。
3. `app/` で `npm run release:bump -- <major|minor|patch>` を実行する。
   - `app/package.json` と `app/package-lock.json` の version が変わる。
   - `app/app.json` は version を持たない(`app.config.ts` が package.json から注入する)
     ので触らない。
4. `git diff` で、変更が version の行だけであることを確認する。

### 4. 法的文書の見直し

前回のリリースから、利用規約・プライバシーポリシー・App Store の申告に響く変更が
入っていないかを確かめる(仕組みの正は `docs/adr/0028`)。

1. `app/` で `npm run release:legal-check` を実行する。直近のタグから HEAD までの
   dependencies・`app.json`・Supabase の migrations と functions・外部 URL の変更が
   Markdown で出る。
2. 候補それぞれについて、外部への送信・外部サービス・権限が変わったかを判断する。
   判断に迷うものはユーザーに確認する。
3. 変わっていて、法的文書がまだ直っていなければ、PR を作らずに止まり、ユーザーに確認する
   (文面の改定は別の Issue・PR で行う。送信が増える変更は文面の公開より先に配信しない)。
4. 出力と判断を、バンプ PR の本文に書く。本文には必ず次のどちらかの1行を入れる。
   - `法的文書: 更新した(#<PR番号>)`
   - `法的文書: 変更なし(<理由>)` 例: 「追加は expo-haptics のみで、端末内で完結し送信が無い」
5. App Store の申告を変える必要があれば、提出前に App Store Connect で更新するよう
   ユーザーに伝える。

### 5. 配信の履歴に追記する

`docs/release/history.md` の先頭(「書き方」の下)に、この版の項を足す。書き方はファイルの冒頭に従う。

1. **新機能**: 手順 1 で読んだ変更のうち、利用者に届くものから「このバージョンの最新情報」の
   文を起こし、ユーザーに確認する。App Store Connect にそのまま貼る文なので、利用者向けの
   言葉で短く書く(過去の版の文体に揃える)。
2. **変更(PR)**: 手順 1 の変更を「利用者に届くもの」と「配信物に影響しない開発まわり」に分けて、
   PR の題と番号を並べる。このバンプ PR 自身は、PR を作った後に番号を足す。
3. **法的文書**: 手順 4 の判断を書く。申告を変えるなら `docs/release/store-listing.md` の
   申告の写しも同じ PR で直す。
4. **fingerprint**: OTA の照合に使うハッシュを生成して書く(`docs/adr/0006`)。fingerprint は
   ファイルの内容から決まるので、このブランチで生成した値がタグを付けるマージコミットと一致する。

   ```bash
   cd app
   npx eas-cli fingerprint:generate --platform ios --environment production
   ```

5. 掲載情報(説明文・キーワードなど)を変える版なら、`docs/release/store-listing.md` も直す。

### 6. リグレッション確認

バンプ PR はコードを変えないので、いまの main がそのままストアに出るものになる。
PR を作る前に、それを E2E で確認する(基準の正は `docs/adr/0014`)。

- **major・minor**:`/regression-test` を実行し、出てきた結果表をバンプ PR の本文に貼る。
- **patch**:手順 1 で読んだ変更に関係するフローだけを流し
  (`maestro test .maestro/<機能>/<フロー>.yaml`)、フローと成否を PR 本文の表に書く。
  関係するフローが無ければ、そう書く。
- 失敗があれば PR を作らずに止まり、ユーザーに確認する。

### 7. PR 作成

1. コミットメッセージは `feat: アプリのバージョンを X.Y.Z に上げる`。本文にこの版で
   配信する変更を書く。コミットには version の行と `docs/release/` の追記を含める。
2. `.github/pull_request_template.md` の構成に従って PR 本文を書き、GitHub MCP の
   `create_pull_request` で作成する。タイトルはコミットメッセージと同じ形式にする
   (squash merge でそのまま main のコミットメッセージになる)。
3. 本文に `Closes #<Issue番号>` と、手順 4 の「法的文書:」の行と見直しの出力を入れる。

### 8. マージ後のタグ付け

1. ユーザーが PR をマージしたことを確認する。
2. `app/` で `npm run release:tag -- --dry-run` を実行し、対象コミットを見せて確認する。
3. `npm run release:tag` で `vX.Y.Z` の annotated タグを作成して push する。
4. タグ一覧(https://github.com/adelppi/chalo/tags)を報告する。
5. 続きのビルド・提出・App Store Connect での審査提出は人が行う。`docs/release/README.md` の
   「2-2」「2-3」を案内する。

## してはいけないこと

- main に直接コミットする。
- PR を勝手にマージする。ユーザーの指示があった場合のみ squash merge で行う。
- マージ前にタグを打つ。タグはバンプ PR の**マージコミット**に付ける(`adr/0025`)。
- 公開済みのタグを付け替える。
- ビルド番号(`ios.buildNumber`)を触る。EAS の remote 管理・自動採番に任せる(`adr/0006`)。
