# 作業の続きはここから（Claude用の道しるべ）

最終更新：**2026-08-04 07:33 JST**

このリポジトリ（`ai-angler-web`）は **GitHub Pages に置く公開Webページ**です。
アプリのソースはここには入っていません。**続きの作業は下のリポジトリ／ブランチで行います。**

## いま進行中の仕事：Android版 PinShare の完成

オーナーの絶対指示は「**iOS版 PinShare と同等の Android 版を完成させる**」。
引き継ぎ一枚は取得後の **`docs/HANDOFF.md`** にすべて書いてあります。

```
git clone -b claude/pinshare-android-backup https://github.com/tak20250211-cyber/ai_angler_app.git pinshare_android
cd pinshare_android
cat docs/HANDOFF.md
```

（Android版PinShareは専用リポジトリを作れなかったため、AI Angler のリポジトリに
ブランチとして間借りしています。`main` は別アプリの AI Angler なので注意。）

## このリポジトリ側の残作業

- `pinshare/privacy.html` … PinShare のプライバシーポリシー（**Google Play 申請に必須**）。
  ブランチ `claude/world-island-rendering-design-a59g7e` にあります。
  **`main` に反映すると公開URLが有効になります。**
  公開後のURL：`https://tak20250211-cyber.github.io/ai-angler-web/pinshare/privacy.html`

## オーナーの絶対方針（全アプリ共通）

1. 完了・区切りの報告には**必ず日本時間**を書く（`TZ=Asia/Tokyo date '+%Y-%m-%d %H:%M JST'`）。
2. **リッチなアプリにする。廉価版・簡易版にしない。**
3. 何をどこから引っ張っているかを**台帳で管理**する（`docs/data_sources.md`）。
4. オーナーはコード操作に不慣れ。**commit〜push まで自動で完結**させ、確認を求めない。
5. 途中経過の報告は不要。**自走**し、オーナーの手が要る所で止めて伝える。
