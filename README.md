# TRKHM（トラカム）v0.4 — 全ステップ実装済み

建設業向け 出勤管理・応援管理・人工集計・会社間マッチング統合プラットフォーム。

- STEP 1: プロトタイプ（trkhm-v2.html / https://trkhm.netlify.app）✅
- STEP 2: Firebase接続 ✅
- STEP 3: 出勤・欠席・応援のFirestore保存＋管理職のみ入力可能 ✅
- STEP 4: PWA強化・CSV/Sheetsバックアップ・FCMマッチ成立通知 ✅

残りはFirebaseコンソールでの設定のみ → **docs/SETUP.md** を上から順に。

## 構成

```
app/                  Next.js 14 App Router（ホーム1画面 + 応援市場タブ）
components/           v1設計書どおりのUI部品（SwRegister=PWA登録）
lib/firebase.ts       初期化（オフライン永続キャッシュ有効）
lib/db/               attendance（4操作）/ market（募集・応募・成立）/ company
lib/permissions.ts    管理職のみ入力可能の判定
lib/csv.ts            今月データのCSVバックアップ（会社シートから）
lib/push.ts           プッシュ通知のトークン登録（VAPIDキー設定時のみON）
lib/migrate.ts        プロトタイプlocalStorageデータの自動取り込み
public/sw.js          Service Worker（オフライン起動＋通知受信）
functions/            Cloud Functions（マッチ成立通知・Sheets日次バックアップ）
firestore.rules       セキュリティルール（自社のみ・出勤入力は管理職のみ）
firestore.indexes.json 複合インデックス定義
docs/SETUP.md         ★最初に読む: Firebaseコンソール設定手順
```

## データ構造（将来拡張を見据えた設計）

```
users/{uid}                          companyId / role（職人アカウントはroleを足すだけ）
companies/{companyId}/               自社専用データ（サブコレクションで隔離）
  workers, sites, partners,
  attendances/{date}_{workerId}      二重入力をID設計で構造的に防止
postings / applications / matches    会社間マッチング（matchesは消さない=履歴）
invites/{code}                       招待コード（複数監督・複数端末）
```

詳細はドライブの設計書 v1 / v2 / v3（Firebase設計）を参照。
"# trkhm" 
