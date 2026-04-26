# threads-hitl-agent ランディングサイト

threads-hitl-agent SaaS の公開ページ(GitHub Pages でホスト)。

## 公開URL
GitHub Pages 有効化後: `https://atsushi0706.github.io/threads-hitl-agent-site/`

## 構成
- `index.html` — ランディングページ
- `legal/privacy_policy.html` — プライバシーポリシー
- `legal/terms_of_service.html` — 利用規約
- `legal/data_deletion.html` — データ削除手順

## ソース
本サイトのソース(Markdown版)とビルドスクリプトは別リポジトリ [threads-hitl-agent (private)](https://github.com/atsushi0706/threads-hitl-agent) の `legal/` および `landing/` 配下にある。

更新時の流れ:
1. `threads-hitl-agent` リポジトリの `legal/*.md` を編集
2. `python landing/_build.py` でHTML再生成
3. 生成された `landing/index.html` と `landing/legal/*.html` を本リポジトリにコピー
4. このリポジトリにcommit + push → GitHub Pages が自動更新
