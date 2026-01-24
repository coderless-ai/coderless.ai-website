# coderless.ai-website

Cloudflare Pages でホスティングするためのリポジトリです（現状はビルド不要の静的サイト）。

## Cloudflare Pages と接続（GitHub連携）

### 1) Cloudflare 側でプロジェクト作成
- Cloudflare Dashboard → **Pages** → **Create a project**
- **Connect to Git** → **GitHub** を選択して連携
  - リポジトリが Private の場合は、GitHub App のアクセス許可で `coderless-inc/coderless.ai-website` を許可してください
- リポジトリ: `coderless-inc/coderless.ai-website`
- Production branch: **`main`**

### 2) ビルド設定（静的サイト）
- Framework preset: **None**
- Build command: **（空）**
- Build output directory: **`.`**

これで `main` への push をトリガーに Cloudflare Pages が自動デプロイします。

## （任意）トップを別ドメインへリダイレクトしたい場合

Cloudflare Pages の **Redirect rules**（推奨）または `_redirects` ファイルで設定できます。


