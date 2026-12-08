# DATA — マスタデータの所在と源流

`osystem/` 配下の各システムが持っているマスタデータと、その源流（source of truth）を整理したもの。新システム作成時はこれを見て、自前で持つか共有先を参照するかを判断する。

**源流**: [`osystem-masters`](https://github.com/kusanaginoturugi/osystem-masters) (Cloudflare Workers + D1)

更新ルール：
1. `osystem-masters` の管理画面 (`/admin`) で更新する (authentik OIDC、admin グループのみ)。
2. 各消費アプリの「マスタ同期」ボタンで自分の D1 / DB に取り込む (pull 型)。

`osystem-masters` の管理 UI で編集すると、その場で読み取り API (`GET /api/...`) にも反映される。消費アプリ側は同期ボタンを押されるまで古い値のまま運用される。

---

## 1. 伝道会マスタ

**源流**: `osystem-masters.fellowships`

`id INTEGER PK AUTOINCREMENT` + `code TEXT UNIQUE NOT NULL`。`id` は不変、`code` はユーザー編集可。論理削除のみ (`active = 0`)。

| カラム | 内容 |
|---|---|
| `id` | 不変の内部キー。消費アプリ側の FK もこれを参照する想定。 |
| `code` | 5 桁文字列。例: `31303` 大江戸、`32204` 富士山。tendo.net への送信にも使う。 |
| `old_code` | 旧コード (4 桁)。`dedications` で歴史データとの突合に使う。 |
| `name` | 正式名。例: `大江戸準総壇`。 |
| `short_name` | 短縮名。例: `大江戸`。一覧表示や入力 UI で使う。 |
| `active` | `1`=有効、`0`=論理削除。 |
| `sort_order` | 一覧表示順。 |

初期投入は 94 件。元データは `dedications/資料/伝道会番号.csv` (4 列: `新番号,旧番号,名称,短縮名`)。CSV は履歴と初期投入用としてリポジトリに残すが、以後は `osystem-masters` 側で編集する。

### 消費アプリの状態

| システム | テーブル | 同期実装 | 備考 |
|---|---|---|---|
| `dailytally2` | `fellowships` | 済 | id (1〜9) → master id (15〜28) リマップ + `enabled` 列で集計対象トグル |
| `bulkpurchase` | `fellowships` (旧 `organizations`) | 要確認 | Rails 版で id 統合 + `organizations` → `fellowships` rename 済み。2026-10 に Workers 版 (自前 D1 `bulkpurchase-db`、別アカウント) へ移行し、Worker には `MASTERS_URL` による同期実装が見当たらない |
| `liberation` | `fellowships` (旧 `evangelism_meetings`) | 済 | id 統合 + `enabled` 列。`color_code` は master に集約、`region_id` / `display_order` は liberation 側に保持 |
| `hachidai-myouou-gomaku` | `denokai` | 一部 | 0015 で `master_fellowship_id` / `code` を master に対応付け (9 件)。同期コードは `MASTERS` service binding 前提だが、`wrangler.jsonc` に binding が無く、本体も別アカウント |
| `dedications-worker` | `fellowships` (旧 `congregations`) | 済 | Rails 版 `dedications` から移行 (2026-12-08)。id は master と一致 + `enabled` 列。管理者が `/fellowships` の「マスタ同期」で `MASTERS_URL` (`wrangler.jsonc` の vars) から取り込む |

---

## 2. 商品マスタ

**源流**: `osystem-masters.items` (初期投入は未実施。`itementry` と `bulkpurchase` のコード突合が完了したら seed migration を投入する別タスク)

| カラム | 内容 |
|---|---|
| `id` | 不変の内部キー |
| `code` | 商品コード |
| `name` | 名称 |
| `value` | 価格 |
| `refund` | 還付額 |
| `unit` | 単位 (任意) |
| `category` | カテゴリ (任意) |
| `active` | 論理削除フラグ |
| `sort_order` | 表示順 |

### 既存の商品マスタ

| システム | テーブル / ファイル | 同期 | 備考 |
|---|---|---|---|
| `itementry` | `items` (Rake: `db/items3.csv`) | TODO | `item_code` の体系を `bulkpurchase` と突合してから集約 |
| `bulkpurchase` | `items` | TODO | `code` 体系を `itementry` と突合してから集約 |
| `register` | ブラウザ localStorage | 当面ノータッチ | 完全スタンドアロン運用 |

---

## 3. 護摩供マスタ

**源流**: `osystem-masters.ceremonies` (9 件、ローマ字 code 付与)

| code | name |
|---|---|
| `hachidai` | 八大明王護摩供 |
| `daigen` | 大元地空護摩供 |
| `jizo` | 地蔵尊王護摩供 |
| `segaki` | 施餓鬼供養護摩供 |
| `hokuto` | 北斗鎮圧護摩供 |
| `rokuzon` | 禄存宝珠護摩供 |
| `chosei` | 長生南十字星護摩供 |
| `myozen` | 妙善閻魔天王護摩供 |
| `chinkon` | 鎮魂四海龍王護摩供 |

### 消費アプリの状態

| システム | テーブル | 同期 | 備考 |
|---|---|---|---|
| `dailytally2` | `ceremonies` | TODO | 既存 id (1〜9) を master の id (1〜9) にリマップ。`tally_items.ceremony_id` の参照も更新 |
| `dedications-worker` | `events` | TODO | 八大明王のみ使用（代理奉納対象） |

---

## 4. 外部コード体系（既に統一済み）

- 聖明王院本部: `99300`
- 各伝道会: `3xxxx` (`osystem-masters.fellowships.code` を正本とする)
- tendo.net への送信 (`dailytally2`) もこのコードを使用

新規でコードが必要な場面では同じ体系を踏襲する。

---

## 5. 認証

| システム | 方式 |
|---|---|
| `osystem-masters` | authentik OIDC (admin グループのみ編集可) |
| `dailytally2` | authentik OIDC / SSO ヘッダ |
| `nimotsu-bango` | authentik OIDC |
| `dedications-worker` | authentik OIDC (`dedications-admin` / `myouou-admins` グループが管理者) |
| `liberation` | authentik OIDC |
| `itementry` | authentik OIDC (権限区別なし。`AUTHENTIK_CLIENT_ID` / `SECRET` が無いと認証なし) |
| `bulkpurchase` | authentik OIDC (`AUTHENTIK_REQUIRED_GROUP` / `AUTHENTIK_ADMIN_USERNAMES`) |
| `hachidai-myouou-gomaku` | なし (未実装) |

`hachidai-myouou-gomaku` 以外は authentik OIDC に揃った (`WisdomKing`, `register` は個人情報を持たないので認証なし)。新規システムも authentik OIDC にする。

---

## 6. 荷物番号台帳

| システム | テーブル / ファイル | 用途 | カラム |
|---|---|---|---|
| `nimotsu-bango` | `baggage_records` / 初期投入元 `data/records.json` | 荷物番号の検索・追加 | `baggage_number`, `fellowship_id`, `person_name`, `issued_at`, `issued_on_text`, `deceased`, `transferred`, `active` |
| `nimotsu-bango` | `fellowships` | 伝道会参照 | `code`, `short_name`, `name`, `sort_order` |

**源流（現状）**: 元 Excel。`tools/convert_excel.py` で `data/records.json` に変換し、`scripts/records-to-sql.mjs` で D1 投入 SQL を生成する。

**方針**:
- 閲覧は authentik ログイン済みユーザー全員に許可。
- 一般ユーザーの追加は自身の伝道会に固定。
- 管理者は全伝道会の追加・更新・無効化が可能。
- 削除は物理削除ではなく `active = 0`。
- 伝道会は将来的に `osystem-masters.fellowships` を共有 D1 で直接参照する予定 ([`D1_CONSOLIDATION.md`](./D1_CONSOLIDATION.md))。

**要確認**:
- 現在の台帳にある `茨城` は `osystem-masters.fellowships` に未登録。正式コードを確認して共通マスタへ追加するか、既存伝道会への修正が必要。

---

## 7. アーキテクチャ

> CF Workers 系は D1 を共有して同期をやめる方向で計画中 → [`D1_CONSOLIDATION.md`](./D1_CONSOLIDATION.md)。下記は現行の構成。

- `osystem-masters` は読み取り API (`GET /api/fellowships` 他) と管理 UI を持つ。
- 消費アプリは pull 型で同期する。管理画面に「マスタ同期」ボタンを置き、`INSERT OR REPLACE` で自分の DB に取り込む。
- CF Workers 系も同アカウントの D1 binding ではなく HTTP 経由で同期する。理由: D1 binding だと cross-DB JOIN ができないため、結局アプリ側にコピーが必要になる。
- 物理削除は禁止。`active = 0` の論理削除のみ。同期で削除済みレコードを誤って復活させないため。
- 同期キーは `id` (master 側の不変 id)。`code` ではない。`code` は人間の都合で変更されうるため。

詳細は [`osystem-masters/README.md`](https://github.com/kusanaginoturugi/osystem-masters)。
