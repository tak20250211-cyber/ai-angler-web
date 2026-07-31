# ai-angler-web 棚卸し結果

実施日: 2026-07-31 / 対象: `tak20250211-cyber/ai-angler-web` @ `19cc347`
方針: コード変更なし。ビルド成果物からの読み取りと、実際に起動しての観測のみ。

> **前提**: このリポジトリは Flutter Web の**ビルド成果物**であり、ソースコードではない。
> 以下「推定」と書いた項目は、`main.dart.js` に残る文字列リテラルからの復元であり、
> ソースを見て確認したものではない。

---

## 1. CLAUDE.md

**存在しない。** リポジトリ内の追跡ファイルは48件で、すべてビルド生成物。
`CLAUDE.md` / `AGENTS.md` の類は一切ない。

## 2. README

**存在しなかった**（本棚卸しで新規作成）。
アプリの目的は `manifest.json` / `index.html` の meta から確認できる:

> 場所・時間・目的から釣りプラン（行き先と釣り方）を提案するアプリ

## 3. 使用フレームワークとバージョン

`pubspec.yaml` は無いため、`assets/NOTICES`（同梱ライセンス表記）と `version.json` から復元。

| 項目 | 値 | 根拠 |
|---|---|---|
| アプリ | `ai_angler_app` v1.21.0 / build 37 | `version.json` |
| Flutter Web | dart2js + **canvaskit** レンダラ | `flutter_bootstrap.js` の `buildConfig` |
| engineRevision | `83675ed27633283e7fc296c8bca22e841224c096` | 同上 |
| Firebase | `firebase_core` / `firebase_auth` / `cloud_firestore` / `firebase_storage` | `assets/NOTICES` |
| Firebase JS SDK | **11.9.1**（gstatic CDN から動的import） | 起動時のネットワーク観測 |
| 地図 | `google_maps_flutter`（+ `web` 実装）/ Google Maps JS API | `NOTICES`, `index.html` |
| 位置情報 | `geolocator`（+ `index.html` 側の素の `navigator.geolocation` 実装） | `NOTICES`, `index.html` |
| ローカル保存 | `shared_preferences` | `NOTICES`, プライバシーポリシー |
| その他 | `http`, `share_plus`, `url_launcher`, `uuid`, `equatable`, `intl`, `xml`, `flutter_lints` | `NOTICES` |

外部APIは **Open-Meteo 3系統**のみ（`api` / `marine-api` / `geocoding-api`.open-meteo.com）。
**LLM API（Anthropic / OpenAI 等）への参照はゼロ。** 「AI」提案はルールベース実装。

## 4. ディレクトリ構成（深さ2）

| パス | 役割 |
|---|---|
| `index.html` | 唯一の手書きコード。Maps JS API のラッパー関数群を定義 |
| `main.dart.js` | dart2js 出力（3.7MB）。アプリ本体 |
| `flutter_bootstrap.js` / `flutter.js` | Flutter Web ローダー |
| `flutter_service_worker.js` | **自分自身を unregister するだけのスタブ**（PWAオフラインキャッシュ無効） |
| `manifest.json` / `icons/` / `favicon.png` | PWA メタデータ |
| `canvaskit/` (37MB) | CanvasKit 一式。**実行時には使われていない**（後述10） |
| `assets/assets/data/spots/` | 同梱の釣り場データ（JSON 7本） |
| `assets/assets/legal/` | プライバシーポリシー（Markdown） |
| `assets/NOTICES` | 同梱OSSライセンス（1.4MB） |

### 同梱データの中身

| ファイル | 件数 |
|---|---|
| `regions.json` | 地域6件（駿河湾 / 遠州・浜名湖 / 伊勢湾・三河湾 / 東京湾 / 相模湾 / 富士・箱根の湖と管理釣り場） |
| `suruga_bay` / `tokyo_bay` / `sagami_bay` / `enshu` / `ise_bay` / `fuji_freshwater` | 詳細スポット計 **53件** |
| `facilities.json` | 海釣り施設 **14件**（全国） |

スポット1件のスキーマ: `id, name, lat, lng, region, prefecture, type, types_allowed, target_fish, facilities, family_friendly, night_fishing, fee, notes, official_url`

## 5. 実装済みの画面・機能（文字列からの推定）

ソースが無いためファイル対応付けは不可。以下は `main.dart.js` 内の文字列から復元した機能単位。

| 機能 | 状態 | 根拠となる文字列（抜粋） |
|---|---|---|
| オンボーディング | 実装済 | 「AI Angler へようこそ」「位置情報を許可して始める」「エリアを選んで始める」 |
| ホーム | 実装済 | 「今日のベストプラン」「今日何が釣れる？」「釣り日和のお知らせ」 |
| プラン作成 | 実装済 | 「釣りプランを作成」「使える時間の内訳」「移動手段と距離」「エサ釣り/ルアー釣り/AIにおまかせ」 |
| プラン結果 | 実装済 | 「おすすめ度」「この釣り方・仕掛けの理由」「タックル（ロッド/リール/道糸/ハリス/ハリ/エサ）」 |
| 安全度判定 | 実装済 | 「ピンの色＝今日の安全度（緑=良/橙=注意/赤=危険）」「本日は海が荒れています。釣行は見合わせを強く推奨します。」 |
| マップ | 実装済 | 「この範囲で再検索」「地図の中心」「現在地へ」「道順を開く」 |
| 海況表示 | 実装済 | 天気/気温/水温/風/波（Open-Meteo 実データ） |
| 潮汐 | 実装済 | 「潮位：気象庁の調和定数から計算」「潮位の目安（今日・明日／1時間ごと）」。**実cm潮位は6港のみ**（清水/東京/御前崎/名古屋/那覇/函館 — コミットメッセージ）。他は相対目安 |
| 釣果記録 | 実装済 | 「釣果を記録」「反応なしも大切な記録です」「釣れたときの潮」。端末内保存（`shared_preferences`） |
| 釣果からの学習 | 実装済 | 「あなたの記録では、水温…」「次回ためす仮説（あなたの記録から・未確定）」「記録が貯まると提案が賢くなります」 |
| 提案の効果測定 | 実装済 | 「この提案は役に立った？（任意）」「この回答はAI提案の効果測定にだけ使います（端末内）」 |
| シェア画像生成 | 実装済 | 「画像を作ってシェア」「ai_angler_catch.png」 |
| **PinShare 連携** | 実装済 | 「PinShareに投稿」「PinShareに公開/非公開で投稿しました」 |
| 設定 | 実装済 | ホームエリア / 単位系 / AIコーチの名前・アイコン / 釣果学習ON-OFF / 位置情報の設定 / プライバシー / OSSライセンス |
| 認証（メール+パスワード） | **UIのみ・未接続** | 「ログイン機能は準備中です（バックエンド接続後に使えます）」 |

### 未実装・モックのまま残っているもの

| 箇所 | 文字列 |
|---|---|
| プラン保存 | 「このプランを保存しました（**モック**）」 |
| ログイン/クラウド同期 | 「ログイン機能は準備中です（サーバー設定の反映後に使えるようになります）」「メール＋パスワードでクラウド保存（**準備中**：バックエンド接続後に有効）」 |
| 写真付き釣果 | 「写真を残すにはログインが必要です」→ ログイン未接続のため実質使えない |
| 釣行チェックリスト | 「釣行チェックリストは**次のタスクで実装予定**です」 |
| 海況の一部 | 「参考データ：**モック**」 |
| エリア拡大 | 「このエリアの釣り場データは準備中です」「詳細スポットは順次拡大中です」 |
| 単位系 | 「将来は世界対応（km/mile・℃/℉の切替を予定）」 |

## 6. TODO / FIXME

生成物のため、ソース中のコメントは残らない。同梱アセット内には2件:

| ファイル | 内容 |
|---|---|
| `assets/assets/legal/privacy_policy.md:39` | `（TODO: 公開前に問い合わせ先メールアドレス／フォームURLを記載する）` |
| `assets/assets/legal/privacy_policy.md:41` | `TODO(公開前): 運営者名・所在地の表記要否を各ストアの要件に合わせて確認する。` |

いずれも**ストア申請前の必須項目**。現状のプライバシーポリシーは問い合わせ先が空欄のまま公開されている。

## 7. git log（直近20件）

| 日付 | ハッシュ | メッセージ |
|---|---|---|
| 2026-07-26 | `19cc347` | feat: 実cm潮位6港（清水/東京/御前崎/名古屋/那覇/函館）・v1.21.0 |

**コミットは全部で1件。** v1.21.0 / build 37 という数字に対して履歴が1件しかない＝
それまでのビルドは履歴を残さず上書き投入されている。**このリポジトリからは開発の経緯を追えない。**

## 8. ブランチと未コミットの変更

- 現在のブランチ: `claude/project-status-ledger-j4cbup`（`main` と同一内容から分岐）
- リモートブランチ: `origin/main`, `origin/claude/project-status-ledger-j4cbup`
- 未コミットの変更: **なし**（本棚卸し開始時点）

## 9. ビルドが通るか

**`flutter analyze` / `flutter build` は実行不可**（`pubspec.yaml` も `lib/` も無いため）。
代わりに、**ビルド済み成果物が実際に起動するか**をヘッドレス Chromium で検証した。

| 検証 | 結果 |
|---|---|
| ローカル配信（`/ai-angler-web/` 配下）+ 起動 | `flutter-view` はマウントされた＝**バンドル自体は健全** |
| CanvasKit の取得元 | `https://www.gstatic.com/flutter-canvaskit/<engineRevision>/chromium/canvaskit.js` を**CDNから取得**。同梱の `canvaskit/` へのフォールバックは発生しなかった |
| Firebase JS SDK | `https://www.gstatic.com/firebasejs/11.9.1/firebase-{app,auth,firestore,storage}.js` を起動時に動的import |
| **gstatic 到達不能時** | **45秒待っても画面は真っ白のまま**（`canvas` 要素0個）。エラー画面もフォールバックも出ない |

> 注: 検証環境は `www.gstatic.com` が遮断されたサンドボックス。通常のネットワークでは到達するため、
> これが本番障害だと断定はできない。ただし **「起動時に gstatic へ到達できないと何も表示されない」**
> という依存構造自体は事実として確認できた。プライバシーポリシーが謳う
> 「釣り場一覧は同梱データで**通信なしで表示**されます」とは整合しない。

## 10. 明らかに使われていないファイルの候補

| 候補 | 判断理由 |
|---|---|
| **`canvaskit/` (37MB)** | 実行時は gstatic CDN から CanvasKit を取得しており、同梱版は読まれない（9の観測）。リポジトリ43MBのうち37MB＝**86%がこれ**。`flutter build web --no-web-resources-cdn` で同梱版を使う設定にするなら必要、しないなら不要。**どちらかに寄せるべき**（現状は「置いてあるが使わない」最悪の状態） |
| `flutter_service_worker.js` | 中身は自分を `unregister()` するだけのスタブ。オフラインキャッシュは効いていない |
| `canvaskit/experimental_webparagraph/` (5MB) | experimental 系。有効化した形跡なし |
| `canvaskit/skwasm*.wasm` (8.5MB) | skwasm レンダラ用。`buildConfig` は `canvaskit` 固定のため未使用 |

## 併せて見つかった、直しておくべき点

1. **プライバシーポリシーの記載と実装がズレている。**
   ポリシーは釣り場データを `assets/data/fishing_spots.json` と書いているが、
   実際は `assets/data/spots/*.json`（7ファイル構成）。公開文書としては修正が必要。
2. **Firebase プロジェクトが PinShare と同一。**
   バンドル内の `FirebaseOptions` は `projectId: pinshare-32af1` / `1:468718267668:web:...`。
   つまり ai_angler_app は **PinShare の Firebase プロジェクトに相乗り**している。
   PinShare 側で Auth プロバイダ・Firestore ルール・課金設定を変えると、こちらに直接影響する。
   （Firebase の Web APIキーは公開前提の値であり、それ自体は漏洩ではない。
   実効的な防御は Firestore / Storage のセキュリティルール側にあるため、**ルールの確認が必要**。）
3. **「メール/パスワード認証が有効化されていません」** という文字列が実装されている＝
   Firebase コンソールで Email/Password プロバイダが未有効。
   ログイン導線が全部ここで止まっており、**写真付き釣果もクラウド同期も動かない**。
4. Google Maps ブラウザキーは `index.html` にコメント付きで平文（`tak20250211-cyber.github.io` へリファラ制限済みと記載）。
   ブラウザキーは公開前提なので設計としては妥当だが、**制限が実際に効いているかはコンソールで要確認**。

---

## 結論：このリポジトリで次にやるべき作業は何で、なぜそれが最優先か

**ソースリポジトリを特定し、GitHub 上に置いて、このリポジトリと紐付けること。**

理由は単純で、**それ以外の作業がどれも着手できないから**。
ここにあるのは `flutter build web` の出力だけで、`lib/` も `pubspec.yaml` もコミット履歴も無い。
上に挙げた「次にやるべきこと」——モックのプラン保存を本実装にする、Firebase の Email/Password を
有効化してログイン導線を通す、プライバシーポリシーの TODO を埋める、37MB の CanvasKit をどちらかに寄せる
——は**すべてソース側でしか直せない**。ここを直接編集しても、次のビルドで丸ごと消える。

v1.21.0 / build 37 まで積み上がっているのに履歴が1コミットしかない現状は、
「ローカルにしかソースが無い」状態を強く示唆する。端末が壊れた時点でプロジェクトが消える。
**バックアップが無いことが、機能の欠落より先に解決すべきリスク。**

次点は **Firebase Email/Password プロバイダの有効化**。
UI・エラーハンドリング・文言まで作り込まれているのに、コンソール設定1つのために
ログイン / クラウド同期 / 写真付き釣果 が全部止まっている。
**コードを1行も書かずに機能が3つ復活する**ので、費用対効果が最も高い。
ただし相乗り先が PinShare のプロジェクトである以上、**PinShare 側の設計判断（SwiftUI/Flutter どちらを本流にするか）が
決まる前に Auth 設定を触ると、後で巻き戻す可能性がある**点には注意。
