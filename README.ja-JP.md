
<p align="center">
  <img src="src/assets/logo.svg" width="128" height="128" alt="MarketingClaw Logo" />
</p>

<h1 align="center">MarketingClaw</h1>

<p align="center">
  <strong>AIマーケティングAgentプラットフォーム — 顧客獲得をチャットのように簡単に</strong>
</p>

<p align="center">
  <a href="#機能">機能</a> •
  <a href="#なぜmarketingclawなのか">なぜMarketingClawなのか</a> •
  <a href="#はじめに">はじめに</a> •
  <a href="#アーキテクチャ">アーキテクチャ</a> •
  <a href="#開発">開発</a> •
  <a href="#コントリビューション">コントリビューション</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-MacOS%20%7C%20Windows%20%7C%20Linux-blue" alt="Platform" />
  <img src="https://img.shields.io/badge/electron-40+-47848F?logo=electron" alt="Electron" />
  <img src="https://img.shields.io/badge/react-19-61DAFB?logo=react" alt="React" />
  <a href="https://discord.com/invite/84Kex3GGAh" target="_blank">
  <img src="https://img.shields.io/discord/1399603591471435907?logo=discord&labelColor=%20%235462eb&logoColor=%20%23f5f5f5&color=%20%235462eb" alt="chat on Discord" />
  </a>
  <img src="https://img.shields.io/github/downloads/Local-AI-X/marketingclaw/total?color=%23027DEB" alt="Downloads" />
  <img src="https://img.shields.io/badge/license-MIT-green" alt="License" />
</p>

<p align="center">
  <a href="README.md">English</a> | <a href="README.zh-CN.md">简体中文</a> | 日本語 | <a href="README.ru-RU.md">Русский</a>
</p>

---

## 概要

**MarketingClaw**は、AI搭載のマーケティング獲得プラットフォームです。[OpenClaw](https://github.com/OpenClaw)をベースに構築され、個人起業家をマーケティングの強者に変えます — マーケティングの専門知識は不要です。

AIマーケティングディレクターとチャットするだけで、トレンド発見、多プラットフォームコンテンツ生成、コンプライアンス審査、クロスプラットフォーム公開を自動的に処理します。代行業者の1/20のコストで、完全なAIマーケティングチームを雇用、セットアップ時間ゼロ。

MarketingClawはベストプラクティスのモデルプロバイダーが事前設定されており、Windowsおよび多言語設定をネイティブにサポートしています。もちろん、**設定 → 詳細設定 → 開発者モード**から高度な設定を微調整することもできます。

<p align="center"><strong style="font-size:1.1em; text-decoration: underline;">完全なエンタープライズ版、専用のサービスサポート、または御社のビジネスシナリオに合わせた導入支援が必要な場合は、<a href="mailto:public@valuecell.ai">public@valuecell.ai</a> までお問い合わせください。</strong></p>

---
## スクリーンショット

<p align="center">
  <img src="resources/screenshot/jp/chat.png" style="width: 100%; height: auto;">
</p>

<p align="center">
  <img src="resources/screenshot/jp/cron.png" style="width: 100%; height: auto;">
</p>

<p align="center">
  <img src="resources/screenshot/jp/skills.png" style="width: 100%; height: auto;">
</p>

<p align="center">
  <img src="resources/screenshot/jp/channels.png" style="width: 100%; height: auto;">
</p>

<p align="center">
  <img src="resources/screenshot/jp/models.png" style="width: 100%; height: auto;">
</p>

<p align="center">
  <img src="resources/screenshot/jp/settings.png" style="width: 100%; height: auto;">
</p>

---

## なぜMarketingClawなのか

AIエージェントの構築にコマンドラインの習得は不要であるべきです。MarketingClawはシンプルな哲学のもとに設計されました：**Agentはツールではなく、パートナーである。** そして、あなたのマーケティングパートナーは、顧客獲得をチャットのように簡単にするべきです。

| 課題 | MarketingClawのソリューション |
|------|----------------------|
| 複雑なCLIセットアップ | ワンクリックインストールとガイド付きセットアップウィザード |
| 設定ファイル | リアルタイムバリデーション付きのビジュアル設定 |
| プロセス管理 | ゲートウェイライフサイクルの自動管理 |
| アプリ更新 | 起動時に更新を確認し、ダウンロードやインストール前に通知 |
| 複数のAIプロバイダー | 統合プロバイダー設定パネル |
| スキル/プラグインのインストール | 組み込みのスキルマーケットプレイスと管理機能 |
| マーケティングに時間がかかる | AIエージェントがコンテンツ作成と公開を自動処理 |
| 代行業者が高額（月5,000-20,000元） | 代行の1/20のコストで完全なAIマーケティングチーム |
| マーケティングのやり方がわからない | AIマーケティングディレクターがチャットで全程ガイド |
| コンテンツのコンプライアンスリスク | 三層コンプライアンス事前審査（広告法+プラットフォーム規則+オリジナリティ） |
| トレンド话题に追いつけない | Weiboトレンド、Baidu指数、RSS監視の自動クロール |
| 多プラットフォーム公開が困難 | Xiaohongshu/Zhihu/CSDN/WeChat/Weibo全プラットフォーム自動公開 |

### OpenClaw内蔵

MarketingClawは公式の**OpenClaw**コアを直接ベースに構築されています。別途インストールを必要とせず、アプリケーション内にランタイムを組み込むことで、シームレスな「バッテリー同梱」体験を提供します。

私たちはアップストリームのOpenClawプロジェクトとの厳密な整合性を維持することにコミットしており、公式リリースが提供する最新の機能、安定性の改善、エコシステムの互換性に常にアクセスできることを保証します。

開発者モードを有効にすると、サイドバーにはネイティブの Dreams ページも表示され、MarketingClaw 内で OpenClaw の記憶レビュー、夢日記、基本メンテナンス操作を扱えます。詳細な診断が必要な場合は、そのページから完全版の OpenClaw Dreams UI も開けます。

---

## 機能

### 🎯 ゼロ設定バリア
インストールから最初のAIインタラクションまで、すべてのセットアップを直感的なグラフィカルインターフェースで完了できます。ターミナルコマンド不要、YAMLファイル不要、環境変数の探索も不要です。

### 💬 インテリジェントチャットインターフェース
モダンなチャット体験を通じてAIエージェントとコミュニケーションできます。複数の会話コンテキスト、Markdownリッチレンダリング、`@agent`直接ルーティングで対象マーケティングエージェントに接続。

### 🔥 トレンド発見
Weiboトレンドの自動クロール、Baidu指数の追跡、RSS監視。キーワードマッチングにより、コンテンツが常に最新のトレンド話題の波に乗ることを確保。

### ✍️ 多Agentコンテンツ生成
製品のセールスポイントを入力すると、MarketingClawのプラットフォーム特化AgentがXiaohongshu、Zhihu、CSDN、WeChat公式アカウント、Weibo向けに適応マーケティングコンテンツを自動生成 — 各コンテンツは各プラットフォームの読者、フォーマット、スタイルに合わせてカスタマイズ。

### 🛡️ コンプライアンス事前審査エンジン
公開前の三層コンプライアンス審査：広告法スクリーニング、プラットフォーム規則チェック、オリジナリティ検出。内蔵禁止語辞書でコンテンツを規制リスクから守ります。

### 📤 全自動プラットフォーム公開
生成されたコンテンツをXiaohongshu、Zhihu、CSDN、WeChat公式アカウント、Weiboに自動同期 — MarketingClawが全プラットフォームで自動公開。Weiboは定時投稿、キーワード監視、AIコメント生成でリード獲得をサポート。

### 🧑‍💼 AIマーケティングディレクター（Director Agent）
オンボーディングマーケティングディレクターAgentが自動的に挨拶、製品情報収集、プラットフォーム特化Agentの調整を行います。これはツールではなく — あなたのマーケティングパートナーであり、戦略を積極的に提案し、マーケティングを継続的に運営します。

---

## はじめに

### システム要件

- **オペレーティングシステム**: macOS 11以上、Windows 10以上、またはLinux（Ubuntu 20.04以上）
- **メモリ**: 最低4GB RAM（8GB推奨）
- **ストレージ**: 1GBの空きディスク容量

### インストール

#### ビルド済みリリース（推奨）

[Releases](https://github.com/Local-AI-X/marketingclaw/releases)ページから、お使いのプラットフォーム向けの最新リリースをダウンロードしてください。

#### ソースからビルド

```bash
# リポジトリをクローン
git clone https://github.com/Local-AI-X/marketingclaw.git
cd MarketingClaw

# プロジェクトの初期化
pnpm run init

# 開発モードで起動
pnpm dev
```

### 初回起動

MarketingClawを初めて起動すると、**セットアップウィザード**が以下の手順をガイドします：

1. **言語と地域** – 使用する言語・地域の設定
2. **AIプロバイダー** – サポートされているプロバイダーのAPIキーを入力
3. **スキルバンドル** – 一般的なユースケース向けの事前設定スキルを選択
4. **検証** – メインインターフェースに入る前に設定をテスト

サポート対象のシステム言語がある場合、ウィザードはその言語を初期選択し、未対応の場合は英語にフォールバックします。

### プロキシ設定

MarketingClawには、Electron、OpenClaw Gateway、またはTelegramなどのチャネルがローカルプロキシクライアントを介してインターネットにアクセスする必要がある環境向けに、組み込みのプロキシ設定が含まれています。

**設定 → ゲートウェイ → プロキシ**を開いて以下を設定します：

- **プロキシサーバー**: すべてのリクエストのデフォルトプロキシ
- **バイパスルール**: 直接接続すべきホスト（セミコロン、カンマ、または改行で区切る）
- **開発者モード**では、オプションで以下をオーバーライドできます：
  - **HTTP プロキシ**
  - **HTTPS プロキシ**
  - **ALL_PROXY / SOCKS**

推奨されるローカル設定例：

```text
プロキシサーバー: http://127.0.0.1:7890
```

注意事項：

- `host:port`のみの値はHTTPとして扱われます。
- 高度なプロキシフィールドが空の場合、MarketingClawは`プロキシサーバー`にフォールバックします。
- プロキシ設定を保存すると、Electronのネットワーク設定が即座に再適用され、ゲートウェイが自動的に再起動されます。
- MarketingClawはTelegramが有効な場合、プロキシをOpenClawのTelegramチャネル設定にも同期します。
- MarketingClawのプロキシが無効な状態では、Gatewayの通常再起動時に既存のTelegramチャネルプロキシ設定を保持します。
- OpenClaw設定のTelegramプロキシを明示的に消したい場合は、プロキシ無効の状態で一度「保存」を実行してください。
- **設定 → 詳細 → 開発者** では **OpenClaw Doctor** を実行でき、`openclaw doctor --json` の診断出力をアプリ内で確認できます。
- Windows のパッケージ版では、同梱された `openclaw` CLI/TUI は端末入力を安定させるため、同梱の `node.exe` エントリーポイント経由で実行されます。

---

## アーキテクチャ

MarketingClawは、UIの関心事とAIランタイム操作を分離する**デュアルプロセスアーキテクチャ**を採用しています：

```
┌────────────────────────────────────────────────────────────────────┐
│                        MarketingClaw デスクトップアプリ                       │
│                                                                    │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │              Electron メインプロセス                            │  │
│  │  • ウィンドウ＆アプリケーションライフサイクル管理                    │  │
│  │  • ゲートウェイプロセスの監視                                     │  │
│  │  • システム統合（トレイ、通知、キーチェーン）                       │  │
│  │  • 自動アップデートオーケストレーション                            │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                              │                                     │
│                              │ IPC（権威ある制御プレーン）             │
│                              ▼                                     │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │              React レンダラープロセス                           │  │
│  │  • モダンなコンポーネントベースUI（React 19）                      │  │
│  │  • Zustandによるステート管理                                    │  │
│  │  • 統一 host-api/api-client 呼び出し                           │  │
│  │  • リッチなMarkdownレンダリング                                 │  │
│  └──────────────────────────────────────────────────────────────┘  │
└──────────────────────────────┬─────────────────────────────────────┘
                               │
                               │ Main管理のトランスポート戦略
                               │（WS優先、HTTP次点、IPCフォールバック）
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│                Host API と Main プロキシ層                        │
│                                                                 │
│  • hostapi:fetch（Mainプロキシ、CORS回避）                         │
│  • gateway:httpProxy（RendererはGateway HTTPに直アクセスしない）    │
│  • 統一エラーマッピングとリトライ/バックオフ                           │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               │ WS / HTTP / IPC フォールバック
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│                     OpenClaw ゲートウェイ                         │
│                                                                 │
│  • AIエージェントランタイムとオーケストレーション                       │
│  • メッセージチャネル管理                                           │
│  • スキル/プラグイン実行環境                                        │
│  • プロバイダー抽象化レイヤー                                       │
└─────────────────────────────────────────────────────────────────┘
```

### 設計原則

- **プロセス分離**: AIランタイムは別プロセスで動作し、重い計算処理中でもUIの応答性を確保します
- **グレースフルリカバリ**: 指数バックオフ付きの再接続ロジックが、一時的な障害を自動的に処理します
- **セキュアストレージ**: APIキーや機密データは、OSのネイティブセキュアストレージ機構を活用します
- **ホットリロード**: 開発モードでは、ゲートウェイを再起動せずにUIの即時更新をサポートします

### プロセスモデルと Gateway トラブルシューティング

- MarketingClaw は Electron アプリのため、**1つのアプリインスタンスでも複数プロセス（main/renderer/zygote/utility）が表示される**のが正常です。
- 単一起動保護は Electron のロックに加え、ローカルのプロセスロックファイルも併用し、デスクトップ IPC / セッションバスが不安定な環境でも重複起動を防ぎます。
- ローリングアップグレード中に旧版/新版が混在すると、単一起動保護の挙動が非対称になる場合があります。安定運用のため、デスクトップクライアントは可能な限り同一バージョンへ揃えてください。
- ただし OpenClaw Gateway の待受は常に**単一**であるべきです。`127.0.0.1:18789` を Listen しているプロセスは1つだけです。
- Gateway の readiness は `system-presence`、`health`、`status` などの OpenClaw コア信号を基準にし、memory、Dreams、チャネルの失敗はグローバルな Gateway 障害ではなく capability degradation として表示します。
- Listen プロセスの確認例:
  - macOS/Linux: `lsof -nP -iTCP:18789 -sTCP:LISTEN`
  - Windows (PowerShell): `Get-NetTCPConnection -LocalPort 18789 -State Listen`
- ウィンドウの閉じるボタン（`X`）は既定でトレイへ最小化する動作で、完全終了ではありません。完全終了する場合はトレイメニューの **Quit MarketingClaw** を使用してください。

---

## ユースケース

### 🎯 個人起業家のマーケティング
マーケティングのやり方がわからない？AIマーケティングディレクターに製品情報を伝えるだけで、トレンド発見、多プラットフォーム適応コンテンツ生成、コンプライアンス審査を全てチャットインターフェースで完結。

### 📱 多プラットフォームコンテンツ生成
製品のセールスポイントを入力すると、MarketingClawがXiaohongshu、Zhihu、CSDN、WeChat公式アカウント、Weibo向けにプラットフォーム特化のマーケティングコンテンツを自動生成 — 各コンテンツは各プラットフォームの読者スタイルに合わせてカスタマイズ。

### 🔍 トレンド発見とモニタリング
Weiboトレンドの自動クロール、Baidu指数の追跡、RSS監視。MarketingClawが最新トレンドを把握し、常に話題の波に乗ったコンテンツを作成。

### 🤖 Weibo自動化とリード獲得
完全自動Weibo Agent：定時投稿、キーワード/トピック監視、AIコメント生成でリード獲得、頻度制御 — 24時間7日稼働、手動介入不要。

---

## 開発

### 前提条件

- **Node.js**: 22以上（LTS推奨）
- **パッケージマネージャー**: pnpm 9以上（推奨）またはnpm
- **Linux（Ubuntu/Debian）**: Electron を実行する前に、必要なシステムライブラリをインストールしてください:
  ```bash
  sudo apt-get install -y libnss3 libgtk-3-0 libxss1 libxtst6 libatspi2.0-0 libnotify4 xdg-utils
  ```
  Ubuntu 24.04以降では、一部のパッケージに `t64` サフィックスが付いています。上記コマンドを実行すると `apt` が自動的に適切なバリアントを選択します。

### プロジェクト構成

```
MarketingClaw/
├── electron/              # Electron メインプロセス
│   ├── main/             # アプリケーションエントリ、ウィンドウ管理
│   ├── gateway/          # OpenClaw ゲートウェイプロセスマネージャー
│   ├── preload/          # セキュアIPCブリッジスクリプト
│   └── utils/            # ユーティリティ（ストレージ、認証、パス）
├── src/                   # React レンダラープロセス
│   ├── components/       # 再利用可能なUIコンポーネント
│   │   ├── ui/          # ベースコンポーネント（shadcn/ui）
│   │   ├── layout/      # レイアウトコンポーネント（サイドバー、ヘッダー）
│   │   └── common/      # 共通コンポーネント
│   ├── pages/           # アプリケーションページ
│   │   ├── Setup/       # 初期セットアップウィザード
│   │   ├── Dashboard/   # ホームダッシュボード
│   │   ├── Chat/        # AIチャットインターフェース
│   │   ├── Channels/    # チャネル管理
│   │   ├── Skills/      # スキルブラウザ＆マネージャー
│   │   ├── Cron/        # スケジュールタスク
│   │   └── Settings/    # 設定パネル
│   ├── stores/          # Zustand ステートストア
│   ├── lib/             # フロントエンドユーティリティ
│   └── types/           # TypeScript 型定義
├── resources/            # 静的アセット（アイコン、画像）
├── scripts/              # ビルド＆ユーティリティスクリプト
└── tests/               # テストスイート
```

### 利用可能なコマンド

```bash
# 開発
pnpm run init             # 依存関係のインストール + バンドルバイナリ（uv、agent-browser）のダウンロード
pnpm dev                  # ホットリロードで起動（不足時は同梱スキルを自動準備）

# コード品質
pnpm lint                 # ESLintを実行
pnpm typecheck            # TypeScriptの型チェック

# テスト
pnpm test                 # ユニットテストを実行
pnpm run test:e2e         # Electron E2E スモークテストを実行
pnpm run test:e2e:headed  # 表示付きウィンドウで Electron E2E を実行
pnpm run comms:replay     # 通信リプレイ指標を算出
pnpm run comms:baseline   # 通信ベースラインを更新
pnpm run comms:compare    # リプレイ指標をベースライン閾値と比較

# ビルド＆パッケージ
pnpm run build:vite       # フロントエンドのみビルド
pnpm build                # フルプロダクションビルド（パッケージアセット含む）
pnpm package              # 現在のプラットフォーム向けにパッケージ化（同梱プリインストールスキルを含む）
pnpm package:mac          # macOS向けにパッケージ化
pnpm package:win          # Windows向けにパッケージ化
pnpm package:linux        # Linux向けにパッケージ化
```

ヘッドレス Linux では Electron テストに表示サーバーが必要です。`xvfb-run -a pnpm run test:e2e` を利用してください。

### 通信回帰チェック

PR が通信経路（Gateway イベント、Chat 送受信フロー、Channel 配信、トランスポートのフォールバック）に触れる場合は、次を実行してください。

```bash
pnpm run comms:replay
pnpm run comms:compare
```

CI の `comms-regression` が必須シナリオと閾値を検証します。
### 技術スタック

| レイヤー | 技術 |
|---------|------|
| ランタイム | Electron 40以上 |
| UIフレームワーク | React 19 + TypeScript |
| スタイリング | Tailwind CSS + shadcn/ui |
| ステート管理 | Zustand |
| ビルド | Vite + electron-builder |
| テスト | Vitest + Playwright |
| アニメーション | Framer Motion |
| アイコン | Lucide React |

---

## コントリビューション

コミュニティからのコントリビューションを歓迎します！バグ修正、新機能、ドキュメントの改善、翻訳など、あらゆる貢献がMarketingClawをより良くするのに役立ちます。

### コントリビューション方法

1. リポジトリを**フォーク**する
2. フィーチャーブランチを**作成**する（`git checkout -b feature/amazing-feature`）
3. 明確なメッセージで変更を**コミット**する
4. ブランチに**プッシュ**する
5. **プルリクエスト**を作成する

### ガイドライン

- 既存のコードスタイルに従う（ESLint + Prettier）
- 新機能にはテストを書く
- 必要に応じてドキュメントを更新する
- コミットはアトミックかつ説明的に保つ

---

## 謝辞

MarketingClawは優れたオープンソースプロジェクトの上に構築されています：

- [OpenClaw](https://github.com/OpenClaw) – AIエージェントランタイム
- [Electron](https://www.electronjs.org/) – クロスプラットフォームデスクトップフレームワーク
- [React](https://react.dev/) – UIコンポーネントライブラリ
- [shadcn/ui](https://ui.shadcn.com/) – 美しくデザインされたコンポーネント
- [Zustand](https://github.com/pmndrs/zustand) – 軽量ステート管理

---

## コミュニティ

コミュニティに参加して、他のユーザーとつながり、サポートを受け、体験を共有しましょう。

| 企業微信 | Feishuグループ | Discord |
| :---: | :---: | :---: |
| <img src="src/assets/community/wecom-qr.png" width="150" alt="WeChat QRコード" /> | <img src="src/assets/community/feishu-qr.png" width="150" alt="Feishu QRコード" /> | <img src="src/assets/community/20260212-185822.png" width="150" alt="Discord QRコード" /> |

---

## スター履歴

<p align="center">
  <img src="https://api.star-history.com/svg?repos=Local-AI-X/marketingclaw&type=Date" alt="スター履歴チャート" />
</p>

---

## ライセンス

MarketingClawは[MITライセンス](LICENSE)の下でリリースされています。本ソフトウェアの使用、変更、配布は自由に行えます。

---

<p align="center">
  <sub>LocalAI-X Teamが❤️を込めて開発</sub>
</p>
