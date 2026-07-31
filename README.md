# ai-angler-web

`ai_angler_app`（Flutter）を **Flutter Web 向けにビルドした成果物（`build/web` の中身）を配信するためのリポジトリ**です。
アプリのソースコード（`lib/`, `pubspec.yaml` 等）はここには含まれていません。

- 公開URL: https://tak20250211-cyber.github.io/ai-angler-web/
- アプリ名 / バージョン: AI Angler / v1.21.0 (build 37) — `version.json`
- 概要: 場所・時間・目的から釣りプラン（行き先と釣り方）を提案するアプリ

## このリポジトリを触るときの注意

- **ここでコードを直接編集しない。** 変更はソースリポジトリ側で行い、`flutter build web --base-href /ai-angler-web/` の出力で丸ごと差し替える。
- `main.dart.js` はコンパイル済みの生成物（約3.7MB）。差分レビューはできない。
- `index.html` だけは手書きのコードを含む（Google Maps JS API のラッパー: Places Autocomplete / Geocoding / Distance Matrix / 現在地取得 / IP位置推定）。
  ビルドで上書きされるため、**ソース側の `web/index.html` が正**。ここだけ直すと次のビルドで消える。

## リポジトリの状態（2026-07-31 時点）

詳細は [`docs/inventory-2026-07-31.md`](docs/inventory-2026-07-31.md) を参照。

- コミットは1件のみ（履歴を持たないスナップショット投入）
- ソースリポジトリの所在がこのリポジトリからは辿れない ← **最優先で解消すべき点**
