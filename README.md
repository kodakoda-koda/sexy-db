# sexy-db(推しセクシー女優コレクション)

推しのセクシー女優を登録して眺める自分用アプリ。6 軸(身長・年齢・胸・肉付き・骨格・顔)から 2 軸を選んだ散布図で比較できる。
仕様は [SPEC.md](./SPEC.md)。

## 開発

```
npm install
cp .env.example .env   # 値を埋める
npm run dev
```

`.env` に `VITE_REPO=local` を書くと Supabase なしで localStorage に保存して試せる(ログイン不要)。

## Supabase の準備

1. プロジェクトを作成し、`supabase/schema.sql` を SQL Editor で実行する。
2. Authentication > Sign In / Providers > Google を有効にし、Google Cloud Console の OAuth クライアント ID / Secret を貼る。
3. Authentication > URL Configuration の Site URL と Redirect URLs に本番 URL と `http://localhost:5173/**` を登録する。
4. Project Settings > API の URL と anon key を `.env` の `VITE_SUPABASE_URL` / `VITE_SUPABASE_ANON_KEY` に書く。

## デプロイ

GitHub Pages。`main` に push すると `.github/workflows/deploy.yml` がビルドして公開する。
公開 URL: https://kodakoda-koda.github.io/sexy-db/
リポジトリの Secrets に `SUPABASE_URL` と `SUPABASE_ANON_KEY` が必要。

### keep-alive

Supabase 無料枠は直近 7 日間の DB 利用が少ないと一時停止する(目安は 1 日数回のリクエスト)。
`.github/workflows/keepalive.yml` が 1 日 2 回 RPC `public.keepalive()` を呼び、`public.keepalive` の 1 行を更新する。
読み取りだけの ping(RLS で 0 件)では止まったため、書き込みを伴う呼び出しにしている。
ワークフローは実行のたびに自分を enable し直して GitHub の 60 日無効化を防ぎ、失敗すると Issue を立てる。
最後に届いた日時は SQL Editor で `select * from public.keepalive;` を実行すると確認できる。
リポジトリの Secrets に `SUPABASE_URL` と `SUPABASE_ANON_KEY` を登録しておく。

## 構成

- `src/domain` 型、カップ換算、年齢計算、相対値の正規化、軸定義
- `src/repo` 保存先の抽象(`Repository`)と実装(Supabase / localStorage)
- `src/auth` Google ログイン
- `src/state` 登録データの読み込みと CRUD、正規化関数、取り消し付き削除
- `src/components` 相対指定スライダー、散布図(SVG)、散布図ビュー(ホバー/固定)、カードなど
- `src/pages` 女優コレクション(一覧・散布図)、女優シングル(閲覧・編集・新規)、ログイン
- `src/appName.ts` 画面に出すアプリ名

## UI 設計

OOUI(オブジェクト指向 UI)で設計している。設計の正本は `design/` にある。

- `design/ui-redesign/OOUI_DESIGN.md` メインオブジェクト・ビュー構成・レイアウト・変更点・例外状態
- `design/ui-redesign/EXISTING_UI_MAP.md` 改修前の UI の記録(As-Is)
- `design/visual-tokens.md` 色・文字・部品の値、`design/visual-system.md` 面・色・操作・部品の役割
- `design/ui-redesign/preview/` 実装のスクリーンショット(スマホ 375×667 / PC 1280×800)
