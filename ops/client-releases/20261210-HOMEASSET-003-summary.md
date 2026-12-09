# Client Release Record

record_type: client_release

release_id: 20261210-HOMEASSET-003

app: HomeAsset (apps/mobile)

status: planned

created_by: Claude（配信前の計画として作成、2026-12-10）

```text
client_distribution: required
client_distribution_status: not_started
client_release_record: ops/client-releases/20261210-HOMEASSET-003-summary.md
```

## 対象機能・source commit

- `9be927bc4250d9cff9cff2ed74d4bbc13a192c61` — feat(mobile): アプリアイコン（家＋チェックリスト）を追加
- `3fcbcf0f1f0162ab577696b44a4992c7d90a0cef` — feat(mobile): アプリアイコンを家＋スパナの案に変更（**配信の対象**。画像だけの変更）
- 対象機能: ホーム画面に表示されるアプリアイコン（青い背景に白い家、その中にスパナ）。これまではアイコン未設定で、Expoの既定アイコンだった
  - `app.json` に `icon`（1024px、`assets/icon.png`）と `android.adaptiveIcon`（前景・背景の画像、背景色 `#1565C0`）を追加
  - 元のSVGを `apps/mobile/assets/icon-src/` に置いた
- 直前のAndroid配布（20261018-HOMEASSET-002、build `0da6a239`、commit `a916f6b`）以降、`apps/mobile`・`packages/shared` の変更は上記2件のみ。
  画面・ロジック・依存パッケージの変更は無い

## 経緯

- 2026-12-10、案1（家＋チェックリスト）でbuild `2cd27d9e-ef1e-4f2d-b38b-295e7b2f1f72` を開始したが、app ownerが案2（家＋スパナ）に選び直したため、
  ビルド中に取り消した（status canceled、成果物なし、未配布）

## 実施主体・承認

- 実施主体: 未定（app ownerの指示を受けたアプリ側チャット）
- 承認: 案2での配信は**未取得**（案1での配信承認は、選び直しにより使わない）。配信はこのreleaseを特定したapp ownerの明示承認後にだけ行う

## server/APIとの前後関係

server_impact: none（`apps/mobile` のアイコン画像と `app.json` だけの変更。`apps/api`・`packages/shared`・VPS構成の変更なし）。
VPS側のgate待ちは無い。

## native変更の扱い

- アイコンはAPKに組み込まれるnativeのリソースで、EAS UpdateのJS配信では変わらない。**Androidは新しいbinaryのビルドと配布が必要**
- `runtimeVersion: appVersion`（`0.1.0` 固定）は変わらない。JS・native moduleの変更は無いため、既存binaryに届くJS updateとの互換性の問題は無い
- Android向けのEAS Updateは発行しない

## 配信計画

### Android

- 方式: EAS Build（内部配布APK）、profile / channel `android-internal`（`eas build --platform android --profile android-internal`）
- 端末への入れ方: 新しいAPKを既存のアプリに上書きインストールする。パッケージ名（`com.example.homeasset`）と署名（EAS管理の鍵）は同じなので、
  ログイン状態などの端末内のデータは残る見込み
- 配信前に確認すること: build ID、fingerprint、build logでadaptive iconのリソースが作られていること
- 配信前のローカル確認（2026-12-10）: `npx expo prebuild --platform android --no-install` で、`mipmap-*` に `ic_launcher`・`ic_launcher_round`・
  前景・背景が生成され（案1の時点で確認。案2は画像の差し替えだけで設定は同じ）、`mipmap-anydpi-v26/ic_launcher.xml` がadaptive iconになることを確認した（生成物は削除済み）
- rollback先: build `0da6a239-20c8-4480-b237-0474613ad45e`（20261018-HOMEASSET-002で配布・verified）のAPKを再配布。アイコンが元に戻るだけで、機能の差は無い

### iOS（Expo Go経由）

- 配信なし。Expo Goで使う間は、ホーム画面のアイコンはExpo Goのものから変わらない
- HomeAssetのアイコンをiPhoneのホーム画面に出すには、iOS向けのbuild（Apple Developer Programへの登録が必要）が要る。今回の範囲外

## test結果（配信前、ローカル）

- `npx tsc --noEmit -p apps/mobile/tsconfig.json`: 成功
- `npx expo config --type public`: `icon` と `android.adaptiveIcon` が設定どおりに読まれることを確認
- アイコン画像（案2で作り直して再確認）: 1024×1024。`icon.png` は透過なし（RGB）、前景は透過あり（RGBA）。丸型・角丸のマスクで家が切れないことをプレビューで確認
- 実機での確認: 未実施（配信後にapp ownerが確認する）

## 配信後に記録すること

build ID、配信日時、対象端末での確認結果（ホーム画面のアイコン、上書きインストール後もログイン状態が残るか）

## secret/認証情報

署名鍵・EAS認証情報の値は記録しない。
