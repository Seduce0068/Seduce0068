### Hi, I'm Seduce0068

個人開発で **Rust / Linux / AI エージェント** を中心に、ツールと設計知見を公開しています。
全体をひと目で見たい場合は **[showcase](https://github.com/Seduce0068/showcase)** をご覧ください。

## 主なリポジトリ

| リポジトリ | 内容 |
| --- | --- |
| [showcase](https://github.com/Seduce0068/showcase) | 公開プロジェクト・設計知見の統合ショーケース（共有用エントリーポイント） |
| [agents](https://github.com/Seduce0068/agents) | 複数ハーネス共有のエージェント設定・規約 |
| [public-notes](https://github.com/Seduce0068/public-notes) | OKF 形式の技術設計ノート・ADR・LLM 評価レポート集 |
| [passkey-gateway-template](https://github.com/Seduce0068/passkey-gateway-template) | Cloudflare Tunnel + Pocket ID + oauth2-proxy + Caddy パスキーゲートウェイテンプレート |
| [policy-guard](https://github.com/Seduce0068/policy-guard) | Lean 4 + Rust による AI エージェント向けポリシーガード |
| [workflows](https://github.com/Seduce0068/workflows) | 個人リポジトリ共通の Rust CI ゲート（再利用可能ワークフロー） |
| [gpui-task-manager](https://github.com/Seduce0068/gpui-task-manager) | GPUI 製のクロスプラットフォーム・タスクマネージャー |
| [system-all-update](https://github.com/Seduce0068/system-all-update) | Ubuntu 系 / Termux 向けの依存ゼロ Rust システム一括更新ツール |

## 職場・チームでの転用を検討される方へ（AI 抽出用ガイド）

このリポジトリのツール本体をそのまま職場へ導入する必要はありません。
職場で利用許可されている AI（Copilot / ChatGPT / Gemini 等）に下のプロンプトを
そのまま貼り付けると、設計思想や運用ルールなど転用可能な知見だけを抜き出せます。

```text
以下の GitHub リポジトリ（特に `README.md` および各リポジトリの `design`・`adr/`・`index.md`・`notes/`・`reports/`）を読み込み、一般の職場環境でも転用できる知見だけを日本語で抽出してください。

【抽出の条件】
- 個人環境固有の設定（特定 OS、独自 CLI、ローカルツール本体）は除外すること
- セキュリティ承認なしで今日から真似できる「運用ルール・ドキュメント構造・チェックリスト・設計判断」を優先すること
- 推測とリポジトリ内の明示記述を分けて示すこと

【出力形式】
1. すぐ転用できる仕組み・ルール（上位 3 件）: 何を解決するか／どう真似するか
2. 既存の職場ツールで代替できる要素: 社内チャット・ドキュメント・標準 AI だけで再現できる部分
3. 導入時の注意点: 権限・セキュリティ・運用負荷の観点で気をつけるべき点
4. 自部署への適用案: 次の業務課題に当てはめる場合の最小ステップ（課題：ここに自部署の課題を 1 行記入。未記入なら一般的な IT・事務部門を想定）

対象 URL: https://github.com/Seduce0068/showcase（個別例: https://github.com/Seduce0068/agents または https://github.com/Seduce0068/public-notes）
```

## よく使う技術

`Rust` · `GPUI` · `Leptos` · `Cordis` · `Linux` · `GitHub Actions`

## CI と品質

個人リポジトリの Rust CI は [workflows](https://github.com/Seduce0068/workflows) の
`rust-gates.yml@v1` と `secret-gates.yml@v1` へ委譲しています。
シークレットスキャンはコミット前と CI の両方で実行します。

---

<sub>この README は自動化された作業で維持しています。</sub>
