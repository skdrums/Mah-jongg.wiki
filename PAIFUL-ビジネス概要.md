# PAIFUL ビジネス概要(文脈共有のハブ)

> **新しいセッションで PAIFUL のビジネスの話をするときは、まずこのページを読む。** 次に [[PAIFUL リリースまでの決定事項とToDo]]。
> 最終更新: 2026-10-05(D3、D1-a/b/c を反映)

## 1. PAIFUL とは
- **Pify**(スタジオに置く牌譜自動生成・テロップ送出システム)で蓄積されるプロ対局の牌譜を、**一般ユーザー向け(toC)に提供するサービス**。paiful.com。
- 牌譜ビューア + 生成AIによる統計検索。Firebase 認証、Stripe 課金まで実装済み。
- ビジネスモデル: プロ団体には Pify を(ほぼ)無償〜低額で提供してデータを集め、toC(PAIFUL)でマネタイズ。利益の一部を団体に還元(新契約案: 好奇心 7 : PP 1.5 : 団体 1.5)。
- 運営: 株式会社好奇心(代表 1 名)。契約上のクライアントは株式会社パーセントプラス(ワイドレジャーの持株会社)。

## 2. 前提資料(ローカルパス)
| 資料 | 場所 | 内容 |
|---|---|---|
| Pify/PAIFUL 提案資料 | `~/go/src/github.com/skdrums/doc/kokishin/output/株式会社好奇心_Pify.md` | 課題・市場・機能・会員数シミュレーション(**まずこれ**) |
| 新契約案(価格 500/1,000 と TAM/SAM/SOM) | 同 `output/mahjong_new_contract_plan.md` | 旧価格・レベニューシェア・団体別の既存契約額 |
| RMU 契約書 | 同 `output/RMU向けテロップ・牌譜システム業務委託契約書.md` | 牌譜データの知財は好奇心、**第三者提供は都度協議**(第5条) |
| 提案スライド画像 | 同 `images/to_pro_pify_paiful_proposal_*.jpg` | 提携先: BS10・高校麻雀・Mリーグ・日本プロ麻雀協会・RMU |
| サブスク設計(決定済み事項の正) | mahjong-core `docs/PAIFUL_SUBSCRIPTION_DESIGN.md` | プラン・価格・線引き |
| AI検索の設計・契約 | mahjong-core `docs/PAIFU_STATS_AI_SEARCH_DESIGN.md` / `docs/STATS_ASK_API.md` | |

## 3. リポジトリ
| 役割 | リポジトリ | 備考 |
|---|---|---|
| PAIFUL フロント(paiful.com) | `skdrums/ramu`(`~/go/src/github.com/skdrums/ramu`) | Vite + React SPA、Vercel。API は持たない。**ローカル checkout は古いので origin/main を見る** |
| 基幹・API・DB・課金・AI検索 | `skdrums/mahjong-core` | `/api/*`、paiful_users、Stripe webhook、BigQuery 統計 |
| 管理画面 | `skdrums/mahjong-admin` | 牌譜の公開状態、会員管理(invitee 付与)、AI検索の用語辞書 |
| 牌譜の編集ツール | `skdrums/paifu-creator` | 誤認識の修正 |
| detector / overlay | `python_playground` / `tyepscript_playground` | Pify 側(映像推論・テロップ) |

## 4. 実装状況の要約(2026-09-20 時点の ramu origin/main)
- **出来ている**: 牌譜ビューア(長考表示・河クリックジャンプ・局面 URL コピー)、AI統計検索(表・グラフ・盤面一覧・聞き返し・残回数)、Firebase 認証、5 プラン + Stripe Checkout/Portal、24 時間無料枠、公開牌譜一覧、団体名マスク。
- **出来ていない(集客・定着まわりが丸ごと)**: トップの実データ(注目の試合・カレンダーはダミー)、選手ページ・団体ページ・順位表、OGP・X 共有・盤面画像、SEO(title が "mahjong-viewer")、GA4 等の計測、通知・お気に入り、モバイル最適化(ヘッダーのみ)、多言語、埋め込み。
- 詳細は [[PAIFUL 機能ロードマップ]] §1。
- **ビーチヘッドはコア競技者(2026-10-04 決定)**。PAIFUL = 麻雀学習の INPUT の最良手段。
- 現在の公開状況: RMU の牌譜は公開、最高位戦・協会はマスク(「A団体」表示)。`plan_gate_enabled` は OFF(全員が全機能を使える)。

## 5. 各ページ
- [[PAIFUL ターゲットユーザー]] — 誰に刺すか(**決定: コア競技者がビーチヘッド**、拡散は選手、推し活ファンは二次)
- [[PAIFUL KPI]] — North Star(週次アクティブ閲覧者)、ファネル指標、目標値のたたき台
- [[PAIFUL 価格設定]] — 決定済み(free/basic 600/premium 1,500/invitee/staff)と未決(年額・トライアル・学割・ローンチ割)
- [[PAIFUL 機能ロードマップ]] — 実装済み / 課金開始までの Must / Should / Later、フェーズ案
- [[PAIFUL リリースまでの決定事項とToDo]] — **決めること D1〜D18 とやること B-1〜B-6**(D1・D2 は決定済み)
- [[PAIFUL 競合・ベンチマーク]] — Mリーグサポーター・NAGA・SYC・天鳳/雀魂との位置関係

## 6. 決定ログ(日付付きで追記していく)
| 日付 | 決定 | 出典 |
|---|---|---|
| 2026-09-16 | 牌譜の公開状態は private / stats_only / public の 3 値 | core PR #153 |
| 2026-09-17 | 統計 DB は BigQuery、AI検索はログイン必須、LLM は Anthropic API | core docs/PAIFU_STATS_AI_SEARCH_DESIGN.md §9 |
| 2026-09-20 | プラン free / basic 600 円 / premium 1,500 円(税込) / invitee / staff。basic は牌譜のみ、AI検索は premium 以上。free は公開 24 時間以内。未ログインはトップのみ。課金単位は個人、団体契約は invitee で表現。既存会員は一律 free | core docs/PAIFUL_SUBSCRIPTION_DESIGN.md |
| 2026-09-20 | AI検索の LLM を Opus 5 → Sonnet 5 に(コスト) | core PR #178 |
| 2026-10-03 | (未決) ビーチヘッド・供給・公開タイミング・未ログイン範囲・価格施策・フェーズ日付 → [[PAIFUL リリースまでの決定事項とToDo]] D1〜D18 | このページ群 |
| 2026-10-04 | **D1 ビーチヘッド = コアに競技している人(勉強したい人・研究したい人・プロ)。PAIFUL は麻雀学習を INPUT(本を読む・他人の麻雀を見る・統計を調べる)と OUTPUT(打つ)に分けたとき、INPUT の最良の手段を目指す** | ユーザー決定、[[PAIFUL ターゲットユーザー]] §1 |
| 2026-10-04 | **D2 プレスリリースの提携団体は RMU・日本プロ麻雀協会・日本プロ麻雀連盟・麻将連合の 4 団体(想定)。初回は RMU・協会の牌譜、連盟・μ は後追い(機能・マスタは先に用意)。BS10 は可能性あり** | ユーザー決定、[[PAIFUL リリースまでの決定事項とToDo]] D2 |
| 2026-10-05 | **D3 公開タイミング: 半荘単位で試合終了後できるだけ早く公開(試合中に出ることはない)。validator エラー無しは自動公開、エラー有りは人がチェック。最遅でも放送終了後 12 時間以内** | ユーザー決定、D3 / [[PAIFUL 機能ロードマップ]] M15 |
| 2026-10-05 | **D1-a コア競技者の線引き = 「ルールは分かっていて、上達のために時間かお金を使っている人」、初心者は対象外。D1-b 最初に置き換える INPUT = 「プロの実戦を条件で引いて見る」(他人の麻雀を見る × 統計を調べる)、本の代替と自分の牌譜検討は v1 でやらない。D1-c リアル勢/オンライン勢は決めない(両方取る)** | ユーザー決定、[[PAIFUL ターゲットユーザー]] §6 |

## 7. 次に話すこと(2026-10-05 時点)
1. D1 の残論点 [[PAIFUL ターゲットユーザー]] §6(D1-d プロの invitee 範囲 / D1-e 学習効果の測り方 / D1-f 何切るモード・向聴数表示 / D1-g ファン向け機能の時期 / D1-h 到達チャネル)。
2. D5 コピー、D6 価格の確定(対外資料との整合)、D7 年額・トライアル・学割・ローンチ割。
3. D2 の残り: 協会のマスク解除時期、連盟・μ の牌譜開始時期、BS10。
4. D8 フェーズの日付を、協会・RMU のリーグ日程と突き合わせて決める。
5. D4 未ログインで見せる範囲(★★)。
