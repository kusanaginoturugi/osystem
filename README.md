# osystem

聖明王院向けに作った業務システム群を置く作業ディレクトリ。多くのサブディレクトリは独立した Git リポジトリ。

## アプリ一覧

| アプリ名 | ディレクトリ | 本番 URL | authentik | GitHub リポジトリ | 作成日 | 更新日 |
|---|---|---|---|---|---|---|
| 聖明王院事務処理システムポータル | [`WisdomKing/`](./WisdomKing) | https://wisdomking.pages.dev/ | なし | [`kusanaginoturugi/WisdomKing`](https://github.com/kusanaginoturugi/WisdomKing) | 2026-04-16 | 2026-10-24 |
| 共通マスタ管理 | [`osystem-masters/`](./osystem-masters) | https://osystem-masters.kusanaginoturugi.workers.dev/ | あり (OIDC) | [`kusanaginoturugi/osystem-masters`](https://github.com/kusanaginoturugi/osystem-masters) | 2026-06-08 | 2026-10-24 |
| 八大明王護摩供 毎日集計 | [`dailytally2/`](./dailytally2) | https://dailytally2.kusanaginoturugi.workers.dev/ | あり (OIDC / SSOヘッダ) | [`kusanaginoturugi/dailytally2`](https://github.com/kusanaginoturugi/dailytally2) | 2026-05-19 | 2026-12-04 |
| 八大明王護摩供 代理奉納 | [`dedications-worker/`](./dedications-worker) | https://dedications.kusanaginoturugi.workers.dev/ | あり (OIDC) | [`kusanaginoturugi/dedications-worker`](https://github.com/kusanaginoturugi/dedications-worker) | 2026-06-21 | 2026-12-08 |
| 超抜式 挙行登録 | [`liberation/`](./liberation) | https://liberation.showway.biz/ | あり (OIDC) | [`kusanaginoturugi/liberation`](https://github.com/kusanaginoturugi/liberation) | 2026-04-08 | 2026-12-08 |
| 道具販売登録 | [`itementry/`](./itementry) | https://itementry.showway.biz/ | あり (OIDC) | [`kusanaginoturugi/itementry`](https://github.com/kusanaginoturugi/itementry) | 2025-12-01 | 2026-11-29 |
| 道具一括注文 | [`bulkpurchase/`](./bulkpurchase) | https://bulkpurchase-worker.myouougoma.workers.dev/ | あり (OIDC) | [`kusanaginoturugi/bulkpurchase`](https://github.com/kusanaginoturugi/bulkpurchase) | 2026-04-13 | 2026-11-27 |
| テンキーレジ | [`register/`](./register) | https://register-xju.pages.dev/ | なし | [`kusanaginoturugi/register`](https://github.com/kusanaginoturugi/register) | 2026-04-10 | 2026-05-17 |
| 荷物番号検索 | [`nimotsu-bango/`](./nimotsu-bango) | https://nimotsu-bango.kusanaginoturugi.workers.dev/ | あり (OIDC) | [`OnoueYumi1207/nimotsu-bango`](https://github.com/OnoueYumi1207/nimotsu-bango) | 2026-06-18 | 2026-10-14 |
| 第32回八大明王護摩供 参加管理 | [`hachidai-myouou-gomaku/`](./hachidai-myouou-gomaku) | https://hachidai-myouou-gomaku.myouougoma.workers.dev/ | なし (未実装) | [`OnoueYumi1207/hachidai-myouou-gomaku`](https://github.com/OnoueYumi1207/hachidai-myouou-gomaku) | 2026-07-29 | 2026-07-30 |

### 構成

| アプリ | 構成 |
|---|---|
| `WisdomKing` | 静的 HTML/JS (Cloudflare Pages) |
| `osystem-masters`, `dailytally2`, `nimotsu-bango`, `dedications-worker` | Cloudflare Workers + D1 |
| `hachidai-myouou-gomaku` | Cloudflare Workers + D1 (`hachidai-gomaku-32`)。`bulkpurchase` と同じ別アカウント (workers.dev は `myouougoma`) |
| `bulkpurchase` | Cloudflare Workers + D1 (`worker/`)。旧入口 `bulkpurchase.showway.biz` は Redirect Rule で 302 (`edge-proxy/` の中継は 2026-12-08 から未使用)。Cloudflare アカウントが他と別 (`11491cf8…`、workers.dev は `myouougoma`) |
| `liberation`, `itementry` | Rails 8.1 / Ruby 3.4.13 (`mise`) |
| `register` | 静的 HTML (Cloudflare Pages) / Python CLI |

作成日と更新日は、各 Git リポジトリの初回コミット日と GitHub (`origin/main`) の最新コミット日 (2026-12-08 時点)。デプロイ日そのものではない。URL と認証方式は、各アプリの README、デプロイ設定、実装と、URL へのアクセスで確認した。

`portal/` は `WisdomKing` リポジトリの古いローカルコピーで、最新コミットが 2026-05-11。上表は、同じリポジトリの新しいコピーである `WisdomKing/` を掲載している。

ポータルのカード定義は `WisdomKing/js/app.js`。新システム追加時は上の表も更新する。
ポータルには上表に無い `道具販売登録システム (2025年度版)` (https://itementry2025.showway.biz/) と `pwnana` (https://pwnana.kusanaginoturugi.workers.dev/) のカードもある (どちらもローカルにリポジトリなし)。
ポータルの代理奉納カードは旧 URL `https://dedications.showway.biz/` のまま。Cloudflare の Redirect Rule で新 URL へ 302 で飛ぶので動くが、`js/app.js` と `_headers` の書き換えは未実施。

各システムが保持しているマスタデータの所在と源流は [`DATA.md`](./DATA.md) を参照。新システムを作る前に必ず読む。

CF Workers 系の D1 を 1 つに統合する計画は [`D1_CONSOLIDATION.md`](./D1_CONSOLIDATION.md) (未着手。Cloudflare アカウント移管と同時に実施)。

## 共通リソース

| ディレクトリ | 用途 | 配布方式 |
|---|---|---|
| [`design/`](./design) | 全アプリ共通の見た目を揃えるための CSS ベース (`base.css` + 確認用 `sample.html`)。`dedications` のスタイルから汎用層を抽出したもの。 | 当面コピー。詳細は [`design/README.md`](./design/README.md) と [`osystem#1`](https://github.com/kusanaginoturugi/osystem/issues/1)。 |
| [`design2/`](./design2) | `design/` をトークン / プリミティブ / アプリ固有の 3 層に分けた次版 (`tokens.css` / `primitives.css` / `app.css`)。 | 詳細は [`design2/README.md`](./design2/README.md)。 |

## アプリ以外の独立リポジトリ

| ディレクトリ | 内容 | GitHub リポジトリ | 作成日 | 更新日 |
|---|---|---|---|---|
| [`ascension/`](./ascension) | システム移行の検討資料 | [`kusanaginoturugi/ascension`](https://github.com/kusanaginoturugi/ascension) | 2026-07-22 | 2026-10-01 |
| [`bulksend/`](./bulksend) | 一括メール送信アプリの計画資料 (未実装) | [`kusanaginoturugi/bulksend`](https://github.com/kusanaginoturugi/bulksend) | 2026-07-15 | 2026-07-22 |

## 命名規則

- ディレクトリ名は lowercase。
- GitHub の所有者やリポジトリ名は、上の表「GitHub リポジトリ」列で確認する。
- `WisdomKing/` と `portal/` は、同じ `WisdomKing` リポジトリのローカルコピー。

## 旧版・運用終了

- [`dedications/`](./dedications) — 代理奉納の Rails 版 ([`kusanaginoturugi/dedications`](https://github.com/kusanaginoturugi/dedications))。2026-12-08 に運用終了し `dedications-worker/` へ移行。本番サービス停止、CI (自動デプロイ) 無効化、Dependabot 設定削除済み。`dedications.showway.biz` は `showway.biz` ゾーンの Redirect Rule で新 URL へ 302。
- `bulkpurchase` の Rails 版 — 2026-10-13 に同じリポジトリ内で Workers 版へ置き換え。Rails 版の最後の状態はコミット `9e39fe9`。旧サーバの `bulkpurchase.service` は停止・無効化済み (2026-12-08 確認)。廃止作業の状況は `bulkpurchase/docs/rails-retirement.md`。
- `.old/Dailytally/` — `dailytally2/` の旧版 (構造を正規化して作り直す前のもの)。アーカイブとしてのみ残す。

## ローカル運用メモ

- 各リポジトリは個別に clone されている。横断的な作業はここで `for d in */; do ...; done` する。
- 現役の Rails 系 (`liberation`, `itementry`) は `mise` で Ruby 3.4.13 を入れる構成 (`.mise.toml` または `.ruby-version`)。Rails は 8.1.4.1。
- CF Workers 系は `node_modules` で 200M+ あるので du に注意。
- ローカルの clone は GitHub より古いことがある (2026-12-08 時点で `WisdomKing`, `osystem-masters`, `dailytally2`, `bulkpurchase` などが未 pull)。作業前に `git pull` する。

## 関連する外部システム

- 認証: `dailytally2` は authentik (OIDC) または SSO ヘッダで権限制御。
- 認証: `hachidai-myouou-gomaku` は認証なし (authentik ログインは未実装)。ログインなしで参加者の氏名・伝道会が見えるが、運用上問題ないと確認済み (2026-12-08)。
- 認証: `nimotsu-bango` は authentik (OIDC) でログイン必須。一般ユーザーは全件閲覧・自伝道会のみ追加、管理者は追加・更新。
- 連携: `dailytally2` は tendo.net への送信、Resend でのメール通知あり。
