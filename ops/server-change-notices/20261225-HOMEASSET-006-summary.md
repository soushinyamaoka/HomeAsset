# Server Change Notice

record_type: server_change

template_type: full

policy_bundle_version: 2026-09-05.1

notice_id: 20261225-HOMEASSET-006

app: HomeAsset

source_branch: main

source_commit: 40b5fa0e54b3d865724eaff77a05bcbc3d84b1de

production_baseline_commit: 5890022b3c45590f92f0b32d0c09bbd48de78f72

release_commits: bef37abbaf5f3828e0267f3ef8fbfd270c6bb0b5, e31d176da4312dc5805f31d2845edbefbb07d4cb, 9be927bc4250d9cff9cff2ed74d4bbc13a192c61, b92783ba341f71896b5b14e973a8490e57e29735, 3fcbcf0f1f0162ab577696b44a4992c7d90a0cef, 9266c536ae161c0c509dbdbf21369927dadfe2f9, 6d4b7e85cb30e1a914a4de9904eb399e0cadde32, 40b5fa0e54b3d865724eaff77a05bcbc3d84b1de

impact_level: L2

status: ready_for_review

created_by: Claude（app ownerの承認による不具合修正・依存更新・検証・文書化、2026-12-25）

production_change: required

vps_management_handoff: required

deployment_status: not_started

## 変更概要

1. 不具合修正（`packages/shared/src/schemas/common.ts`）: 任意の文字列・URL・日付の入力で `null` を未入力として受け付ける
2. 依存の更新（`apps/api/package.json`、`package-lock.json`）:
   `fastify` 5.12.10、`@fastify/jwt` 10.2.10、`fast-jwt` 6.3.8、`@fastify/proxy-addr` 5.1.3、`find-my-way` 9.10.2、`semver`（fastify配下）7.8.6

## 変更理由

- 不具合: モバイルは空欄を `null` で送るが、APIの入力検証が `null` を拒否し400を返していた。メンテナンス・修理・消耗品・付属品・
  スペック・リンク・ネットワーク情報の7画面で、任意の文字欄が1つでも空だと保存できない
- 依存: notice 005の反映後に公開されたadvisoryの修正版へ上げる

| package | 該当advisory | 本APIでの発動条件 |
|---|---|---|
| `fastify` | GHSA-5jx6-q7gq-p2vm（high、細切れのbodyによるメモリ増幅DoS） | 既定設定で該当。前段のproxyがbodyをbufferする場合は影響しない（NginxのbufferingはVPS側で未確認） |
| `fastify` | GHSA-xf8g-mcp2-r5vm（high、早期切断による認証すり抜け） | 非同期I/Oをする後続hookが条件。本APIの認証以外のhookはログ用 `onResponse` のみで、該当しない見込み |
| `fastify` | GHSA-7qrp-hgc9-5878（high、HTTP/2）、GHSA-5qj4-j8jg-phhx・GHSA-fqjj-x8w6-f5vq・GHSA-3qgw-9275-xf8w（medium、header schema・handlerTimeout） | 機能を使っていない |
| `@fastify/jwt` | GHSA-c76c-2mq5-6g7m（high、鍵が関数のとき） | 鍵は固定文字列のため条件外 |
| `fast-jwt` | GHSA-x5p4-mc3j-gqf5（high、空のArrayBuffer鍵） | 同上 |
| `@fastify/proxy-addr` | GHSA-fmr2-3fr5-78g8（medium、IPv6 zone識別子） | `trustProxy` を使っていない |

- 版の選び方: 修正を含む版のうち、新しすぎないものにした。`fastify` 5.12.10は2026-12-15、`@fastify/jwt` 10.2.10は2026-12-22、
  `fast-jwt` 6.3.8は2026-12-10の公開で、修正を含む最小の版。`find-my-way` は公開翌日の9.11.0を避け、fastifyの要求（^9.10.0）を満たす9.10.2（2026-11-19公開）に固定した

## release境界

baselineはVPS管理側の `production_deployments.yaml` の `5890022`（task 20261022-005、verified）。codex worktree `5864` の版で確認した。
`C:\work\PRG\Sakura\Dev\vps-server-management` の同ファイルは `d11a8a9` のままで古い。baselineはsource commitの祖先。

| commit | 内容 | deploy artifactへの影響 |
|---|---|---|
| `bef37ab` | docs(ops): notice 005を依存の版の指摘に対応して再提出 | なし |
| `e31d176` | docs(ops): client release 002を配信結果と実機確認でverifiedへ更新 | なし |
| `9be927b` | feat(mobile): アプリアイコン（家＋チェックリスト）を追加 | なし |
| `b92783b` | docs(ops): アプリアイコンのAndroid配信計画(20261210-HOMEASSET-003)を追加 | なし |
| `3fcbcf0` | feat(mobile): アプリアイコンを家＋スパナの案に変更 | なし |
| `9266c53` | docs(ops): client release 003を案2（家＋スパナ）に更新し、取り消したbuildを記録 | なし |
| `6d4b7e8` | fix(shared): 任意項目の空欄(null)を受け付け、資産の子テーブルを保存できるようにする | **あり**（1ファイル） |
| `40b5fa0` | fix(deps): fastify・@fastify/jwtなどを脆弱性の修正版へ更新 | **あり**（2ファイル） |
| 本noticeのcommit | 本noticeの追加（docsのみ） | なし |

artifact対象の差分は `apps/api/package.json`、`package-lock.json`、`packages/shared/src/schemas/common.ts` の3ファイル。
Dockerfile、compose、`.dockerignore`、`apps/api/src`、`apps/api/prisma` は差分0。mobileのcommit（アイコン）はartifact対象外で、別のclient releaseで扱う。
未追跡の月次レポート関連（`docs/monthly-*.md`、`scripts/monthly-report/`）は本releaseに含めない。

## server_impact判定

server_impact: notify

判定理由: API imageの再構築とcontainer入れ替え、runtime依存（HTTP framework・JWT検証）の更新を伴う。port、bind、domain、TLS、health、
env/secret、DB schema、cron/worker、log形式、起動command、Node.jsは変えない。既存データの値・意味も変えず、従来400だった入力を受け付けるだけなのでL2とする。

## 現在と変更後

| 項目 | 現在（`5890022`） | 変更後 |
|---|---|---|
| 任意項目が `null` の登録・更新 | 400 | 201 / 200（DBにはNULLで保存） |
| fastify / @fastify/jwt / fast-jwt | 5.12.7 / 10.2.5 / 6.3.4 | 5.12.10 / 10.2.10 / 6.3.8 |
| @fastify/proxy-addr / find-my-way / semver | 5.1.1 / 9.9.0 / 7.8.1 | 5.1.3 / 9.10.2 / 7.8.6 |
| 追加package | - | `@fastify/error` 5.0.0（@fastify/jwt配下） |

## 影響対象

- service/container: Composeの `api` のみ（image再構築・再起動）。`postgres` は変更しない
- URL/port/health: 変更なし（`GET /health` 200）
- cron/timer/worker: なし
- dependency: 上記npmパッケージのみ
- data/DB/volume: migration追加なし
- log/monitoring: 変更なし

## production変更

- 必要性: あり
- 想定作業: `npm run deploy` によるAPI imageの再構築と `api` containerの入れ替え（VPS管理側の計画・承認に従う）
- downtime: container入れ替え時の短時間の再起動のみ
- maintenance window: 不要（家族利用のみ）

## 利用者への影響

- user_maintenance_impact: possible（deploy時の短時間の再起動）
- 対象利用者・機能: 家族のみ。反映後は上記7画面が空欄ありでも保存できる。ログイン中のトークンはそのまま使える
- 通知方法: 不要（app ownerが直接把握）
- client配信: 不要。配信済みのアプリのまま直る

## env・secret contract

- 変更: なし
- 変数名・secret種類のみ: なし
- provisioning/rotation: 変更なし

## Data・migration・backup

- schema/format変更: なし
- migration: なし
- backup対象: 追加backupは不要。通常のdeploy前backup方針に従う
- restore確認: 該当なし
- backward compatibility: 同じDBに新旧imageを同時に接続し、互いに発行したトークンと登録データを扱えることを確認した
- transaction・同時実行: 書き込み処理は変えていない（入力検証のみ）

## Deploy・rollback

- deploy前提: VPS管理側の承認。直前に `git status` と `deploy.ps1 -DryRun` を確認する
- deploy手順の変更: なし
- rollback方法: image rollbackのみ。現行image `sha256:065eb239…d5a3f5`（task 20261022-005）へ戻すか、`5890022` から再buildする。data rollbackは不要
- rollback開始条件: health 200にならない、ログインや一覧取得が失敗する、errorログが継続する場合
- rollback成功判定: health 200、未認証の保護API 401、ログインと一覧取得の成功
- rollback時の注意: 7画面の不具合と脆弱性も元に戻る
- rollback不能条件: なし

## Health・テスト

- health contract変更: なし
- 実施テスト（ローカルのDocker、production非接続、2026-12-25）。新imageはsource commitと同じ内容をgit archiveしたclean sourceから
  `--no-cache` でbuildし、旧imageは `5890022` から作った。Node 24.22.1、使い捨ての `postgres:16-alpine`
- 結果:
  - 新imageの中の版が上表と一致。health 200
  - 不具合の再現と修正: 空欄ありのメンテ登録が旧は400、新は201
  - 7種類の子データで、空欄での登録、1項目だけ空、全部入力、空に戻す更新、不正なURL・日付や必須項目の欠落の拒否を確認。75項目中74項目が合格。
    残る1項目は資産本体の更新で、保存は成功するが空文字がNULLではなく空文字で残る。修正前後の検証関数の比較で既存の動きと確認し、本変更の対象外とした
  - 新旧比較: GET 12件（うち1件は存在しないrouteで双方404）、トークン11種（期限切れ・別の鍵・改ざん・`alg: none`・配列・`userId` なし等）、
    変則的なURL 14件で、応答がすべて一致。未認証で200になるものはなし
  - SIGTERMで `shutdown` を記録してexit 0。deprecation・error levelのログなし
  - ホスト（`npm ci` 後）: shared/apiのbuild、mobileの `tsc --noEmit`、`log:selfcheck`、`ai-export:selfcheck` がOK
  - `deploy.ps1 -DryRun`: 送信78件。`.env`・未追跡ファイル・`node_modules`・`dist` の混入なし
- 未実施テストと理由:
  - productionでの起動、スマホ実機での保存は未実施（反映後にapp ownerが確認する）
  - 各advisoryの攻撃の再現はしていない
  - `npm test` は未整備

## Log・監視

- log量/形式/保存先変更: なし
- 新しいalert条件: なし
- secret/個人情報対策: 変更なし。検証のsecret・パスワードは使い捨て

## 提出前セルフチェック

正本: `C:\work\PRG\Sakura\Dev\vps-server-management\docs\templates\server_change_notice_pre_submission_checklist.md`（checklist_version 2）

- [x] production baselineとrelease全commit・build入力差分を確認した
- [ ] source commitとnoticeをremoteの対象branchへpushした（作成時点では未push。app ownerの承認後にpushし、実remoteとの一致を確認する）
- [x] data更新のtransaction・同時実行・途中失敗・再実行を確認した（入力検証のみの変更で、書き込み処理は不変）
- [x] image rollbackとdata rollback、backup/restore条件を分けた
- [x] job/log/retention、runtime/dependency、client配信の該当有無を確認した（job・log・client配信は該当なし）
- [x] app owner、VPS review、production承認、client配信承認を分離した
- [x] secret非混入を確認した。tracked working treeは本noticeのcommit後にcleanになる
- [x] 依存を `npm audit` と各GitHub repositoryのadvisoryの両方で照合した（API依存101件、うちruntime 94件）

未確認・該当なしの理由: VPS管理側のpreflight（`review_notice_preflight.ps1`）は、この環境に必要なPowerShell 7が無いため未実施。

## 未解決事項

更新後も残るadvisoryは次の4件。

| package | advisory | 残す理由 |
|---|---|---|
| `zod` 3.25.76（runtime） | GHSA-mrhx-c7xc-m3w5（high、巨大な配列の検証でメモリ枯渇） | 修正は4.6.6以降だけで、破壊的更新のため別途対応する。bodyは既定の1 MiB上限があり、配列を受けるrouteは認証が必要 |
| `@fastify/cors` 10.1.0（runtime） | GHSA-8c3j-mm64-257c（low、onSend hook併用時のpreflightでDoS） | `onSend` hookを使っていない。修正は11.4.0以降（メジャー更新） |
| `esbuild` 0.28.0（開発用） | GHSA-g7r4-m6w7-qqqr（low） | Windowsの開発サーバが対象。本番では実行しない |
| `esbuild` 0.28.0（開発用） | GHSA-gv7w-rqvm-qjhr（high） | Deno moduleが対象。Denoを使っていない |

- APIにログイン試行の回数制限が無い（既存の事象、本変更の対象外）。Nginx側の制限の有無は未確認

## 希望時期

7画面で保存できない不具合が続いているため、VPS管理側の都合がつき次第の反映を希望する。

## VPS管理チャットへの引き継ぎ

- 引き継ぎ要否: 必要
- ユーザーへの案内: 実施済み（最終回答に記載）
- VPS管理チャットへ渡すローカル絶対path: `C:\work\PRG\HomeTools\HomeAsset\HomeAsset\ops\server-change-notices\20261225-HOMEASSET-006-summary.md`

## Approval

- app owner: 修正・依存更新・commitと、VPS管理への引き継ぎ文の作成をチャットで承認（2026-12-25）。production反映の承認ではない
- VPS management review: 未実施
- production approval: なし
- related task_id: なし
