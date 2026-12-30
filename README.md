### Hi, I'm Seduce0068

個人開発で **Rust / Linux / AI エージェント** を中心に、ツールと設計知見を公開しています。
全体をひと目で見たい場合は **[showcase](https://github.com/Seduce0068/showcase)** をご覧ください。

## 主なリポジトリ

| リポジトリ | 内容 |
| --- | --- |
| [showcase](https://github.com/Seduce0068/showcase) | 公開プロジェクト・設計知見の統合ショーケース（共有用エントリーポイント） |
| [agents-template](https://github.com/Seduce0068/agents-template) | 複数ハーネス共有のエージェント設定・スキル・規約テンプレート |
| [public-notes](https://github.com/Seduce0068/public-notes) | OKF 形式の技術設計ノート・ADR・LLM 評価レポート集 |
| [passkey-gateway-template](https://github.com/Seduce0068/passkey-gateway-template) | Cloudflare Tunnel + Pocket ID + oauth2-proxy + Caddy パスキーゲートウェイテンプレート |
| [policy-guard](https://github.com/Seduce0068/policy-guard) | Lean 4 + Rust による AI エージェント向けポリシーガード |
| [patch-gate](https://github.com/Seduce0068/patch-gate) | 依存ゼロ Rust 製の上流パッチ fail-closed 検証（Gate 0–4）＆ Atomic 昇格 CLI |
| [workflows](https://github.com/Seduce0068/workflows) | 個人リポジトリ共通の再利用可能ワークフロー（`rust-gates` / `secret-gates` / `security-gates` / `pr-harness-guard` / `lint-gates`） |
| [gpui-task-manager](https://github.com/Seduce0068/gpui-task-manager) | GPUI 製のクロスプラットフォーム・システムタスクマネージャー（native + wasm） |
| [gpui-file-explorer](https://github.com/Seduce0068/gpui-file-explorer) | GPUI 製のクロスプラットフォーム・ファイルエクスプローラー |
| [system-all-update](https://github.com/Seduce0068/system-all-update) | Ubuntu 系 / Termux 向けの依存ゼロ Rust システム一括更新ツール |

## 職場・チームでの転用を検討される方へ（AI 抽出用ガイド）

ツール本体をそのまま職場へ導入する必要はありません。
職場で利用許可されている AI（Copilot / ChatGPT / Gemini 等）向けの抽出用プロンプトは **[showcase（AI 抽出用プロンプト）](https://github.com/Seduce0068/showcase#職場チームでの転用を検討される方へai-抽出用プロンプト)**、コード実装と設計知見のライセンス上の切り分けは **[showcase（ライセンス）](https://github.com/Seduce0068/showcase#ライセンス)** に一本化しています。

## よく使う技術

`Rust` · `GPUI` · `Leptos` · `Cordis` · `Linux` · `GitHub Actions`

## CI と品質

主な個人リポジトリの CI は [workflows](https://github.com/Seduce0068/workflows) の再利用可能ワークフロー（`rust-gates.yml` / `secret-gates.yml` / `security-gates.yml` / `pr-harness-guard.yml` / `lint-gates.yml`、コミット SHA 固定）へ委譲しています（採用状況はリポジトリごとに異なります）。
シークレットスキャンはローカルの pre-commit と対応リポジトリの CI で実行します。

---

<sub>この README は自動化された作業で維持しています。</sub>

## 支援について / Support

これらのソフトウェア・資料は無料で利用できます。開発の応援として、JPYC によるコーヒー 1 杯分の任意支援をいただけると励みになります（対価・優先サポート等の見返りはありません）。

This software and its documentation are free to use. Voluntary JPYC tips are appreciated if you find them helpful (no perks or priority support are provided in return).

- **OpenPay（QR / ウォレット接続・Tip link）**: [OpenPay (JPYC)](https://open-pay.jp/tip/0x0489763d8eE34767ef409A814f274B1f46D45f9C?token=jpyc&name=Seduce0068&color=%232563eb)
- **直接送金 / Direct transfer（Polygon 推奨 / Polygon recommended）**: `0x0489763d8eE34767ef409A814f274B1f46D45f9C`
  - 同一アドレスで Avalanche C-Chain / Kaia / Ethereum 上の JPYC も受け取れますが、ガス代を抑えるため Polygon での送金を推奨しています。
  - The same address also accepts JPYC on Avalanche C-Chain, Kaia, and Ethereum, though Polygon is recommended for low gas fees.
