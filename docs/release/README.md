# リリースの手順

日常開発の起動から、ストア版の提出・OTA の配信までの手順。忘れないための備忘録で、
前提の設定やトラブル対応までは書かない。なぜこの形にしたかは各 ADR を見る。

| ファイル | 持つもの |
|---|---|
| `README.md`(このファイル) | 手順 |
| `store-listing.md` | App Store の掲載情報とプライバシー申告の写し |
| `history.md` | 版ごとに何を配信したか(ストア版・OTA) |

- 掲載情報・新機能の文・申告は、このディレクトリを正にして App Store Connect へコピペする(`adr/0029`)。
- バージョンの上げ方とタグ: `adr/0025`。EAS・OTA の方針: `adr/0006`。法的文書の見直し: `adr/0028`。

**コマンドはすべて `app/` で実行する。** `eas` は `npm i -g eas-cli` で入れたもの。入れていなければ
`npx eas-cli` に読み替える。

---

## 1. 日常開発の起動

```bash
cd app

# 開発用の環境変数を .env.local に書き出す(初回と、EAS 側の値を変えたとき)
npx eas-cli env:pull development

# 開発用ビルド(Dev Client)を作って入れる。実機かシミュレータを選ぶ
# ネイティブモジュールや app.json を変えたときも、これで作り直す
npx expo run:ios --device

# Metro を起動する。2回目以降は、ビルド済みのアプリを開いてこれだけでよい
npm run start
```

## 2. ストア版

### 2-1. バージョンを上げる(`/release`)

`/release <major|minor|patch>` を実行する。Issue の起票・バンプ・法的文書の見直し・
`history.md` への追記・リグレッション・PR 作成まで進む。PR をマージしたら、
`/release` の続きでマージコミットに `vX.Y.Z` のタグを付ける。

### 2-2. ビルドして提出する

```bash
cd app
git checkout vX.Y.Z

# 本番用の .ipa を手元でビルドする。ビルド番号は EAS が自動で上げる
eas build --platform ios --profile production --local

# できた .ipa を App Store Connect へアップロードする
eas submit --platform ios --path <ipa ファイルのパス>

git checkout main
```

- `.ipa` は `app/` にできる(`build-<数字>.ipa`)。`.gitignore` 済み。提出したら消してよい。
- アップロードしたビルドは、App Store Connect の処理が終わるまで数分〜数十分かかる。

### 2-3. App Store Connect で審査に出す

1. 新しいバージョン(`X.Y.Z`)を作り、アップロードしたビルドを選ぶ。
2. 「このバージョンの最新情報」に `history.md` の「新機能」の文を貼る。
3. 掲載情報(`store-listing.md`)を変えた版なら、変えた項目を貼る。
4. `history.md` の「法的文書」で申告を変えるとした版なら、「アプリのプライバシー」を
   `store-listing.md` の申告に合わせる。**審査に出す前に**行う(`adr/0028` の 5.)。
5. 審査に提出する。承認されると自動でリリースされる(`store-listing.md`)。

## 3. OTA(JS だけの修正を審査なしで届ける)

届くのは `expo-updates` を含むストア版(1.4.0)以降。ネイティブの変更やバージョンの変更を
含むと fingerprint が変わって届かないので、そのときはストア版として出す(`adr/0006`)。

1. 届けたい変更を main にマージしておく。**main にマージ済みのコミットからだけ配信する**(`adr/0028`)。
2. `history.md` に OTA の項を追記する PR を作り、マージする(書き方は `history.md` の冒頭)。
   送信・権限が増える変更なら、法的文書の改定が先に main にマージされていることを確かめる。
3. main の最新で、届け先のストア版の fingerprint(`history.md` に控えたハッシュ)と照合する。

   ```bash
   cd app
   git checkout main && git pull
   eas fingerprint:compare <history.md に控えたハッシュ>
   ```

   一致しなければ OTA は届かない。ストア版として出す(2.)。

4. 配信する。

   ```bash
   eas update --channel production --environment production --message "<変更の要約>"
   ```

5. 問題があれば、直前の正常な update を再パブリッシュするか、publish をロールバックして戻す(`adr/0006`)。
