### Hi, I'm Seduce0068

個人開発で **Rust / Linux / AI エージェント** を中心に、ツールと実験を公開しています。

## 主なリポジトリ

| リポジトリ | 内容 |
| --- | --- |
| [deepseek-harness](https://github.com/Seduce0068/deepseek-harness) | プラグインで組み替える AI エージェントハーネス（fork） |
| [passkey-gateway](https://github.com/Seduce0068/passkey-gateway) | Cloudflare Tunnel + Pocket ID + oauth2-proxy のパスキーゲート |
| [agents](https://github.com/Seduce0068/agents) | 複数ハーネス共有のエージェント設定・規約 |
| [workflows](https://github.com/Seduce0068/workflows) | 個人リポジトリ共通の Rust CI ゲート（再利用可能ワークフロー） |
| [gpui-task-manager](https://github.com/Seduce0068/gpui-task-manager) | GPUI 製のクロスプラットフォーム・タスクマネージャー |
| [openrustbooks](https://github.com/Seduce0068/openrustbooks) | Rust 製の電子書籍リーダー（開発中） |

## よく使う技術

`Rust` · `GPUI` · `Leptos` · `Cordis` · `Linux` · `GitHub Actions`

## CI と品質

個人リポジトリの Rust CI は [workflows](https://github.com/Seduce0068/workflows) の
`rust-gates.yml@v1` と `secret-gates.yml@v1` へ委譲しています。
シークレットスキャンはコミット前と CI の両方で実行します。

---

<sub>この README は自動化された作業で維持しています。</sub>
