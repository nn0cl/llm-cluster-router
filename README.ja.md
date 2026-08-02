# LLM Cluster Router

ローカル Ollama、OpenAI 互換 API、Anthropic Claude、xAI Grok、ローカル Codex SDK
をまたいでコンパクトな LLM タスクパッケージをルーティングし、許可された
プロジェクトルート内にだけ出力するエージェント向けツールです。

[English README](README.md)

**一言で:** タスクごとに最適なモデル実行先を選び、コストを抑えつつ、安全な
出力パスを強制する薄いルーティング層。

## プロジェクトの状態

**このリポジトリは開発中（pre-stable）です。**

- 設定形式、プロバイダ ID、skill 配置、CLI フラグ、ドキュメントは、長い非推奨
  期間なしに破壊的に変わり得ます。
- サンプルのモデル名や host URL は例であり、本番既定ではありません。
- `main` は統合ブランチです。固定した表面が必要ならコミットを pin するか
  リリースアーカイブを使い、まだ SemVer 安定を前提にしないでください。
- 評価、ローカルツール、エージェント実験向けです。本番利用は自己責任で pin・
  テスト・運用レビューを行ってください。

## なぜ使うか

- **コスト管理:** 小さなタスクは無料のローカルモデルへ。深い推論が必要なときだけ
  有料 API へ段階的に上げられる。
- **プロバイダ横断:** 1 つのタスクパッケージ形式と設定ファイルで Ollama / OpenAI /
  Anthropic / xAI Grok / Codex SDK を扱える。
- **エージェント連携:** CLI、agent skill、任意の MCP server として同じルーティング
  ロジックを使える。

## 30 秒デモ

設定済みプロバイダを確認:

```sh
python3 scripts/ollama_cluster_manager.py status_check \
  --config references/ollama_cluster_config.sample.json
```

タスクを実行（有料プロバイダを使う設定のときだけ API キーを設定）:

```sh
python3 scripts/ollama_cluster_manager.py execute_task \
  --config references/ollama_cluster_config.sample.json \
  --allowed-root "$PWD" \
  --task-package references/example-task-package.json \
  --output-path generated/demo-output.txt
```

開発時の調査には `--debug` を付けられます（安全な構造化イベントを stderr へ。
プロンプト本文・資格情報は出しません）。詳細は [English README](README.md)
の 30-second demo と安全性の節を参照してください。

## できること

- コンパクトな JSON **タスクパッケージ**（system prompt、context、instruction、
  任意の routing profile）を受け取る。
- 設定に基づきプロバイダとモデルを選択する（`easy` / `standard` / `hard` /
  `agentic` の **profile ベースルーティング** を含む）。
- モデル呼び出し**前**に `--allowed-root` 配下かどうかを検証する。
- 生成テキストの Markdown コードフェンス 1 重を除去してから書き込む。
- 生成全文を返さず、metadata（provider、model、profile 証拠、バイト数）で報告できる。

## できないこと

- エージェント全体のオーケストレーション、ツール計画、多段ワークフロー。
- 自動料金計算、クォータ追跡、SaaS 的ガバナンス。
- 永続化、監査 DB、チーム管理 UI。
- 設定根拠なしの、より高価なモデルへの黙示的エスカレーション。

設計詳細: `docs/architecture/README.md`。プロファイル一覧:
`docs/architecture/model-routing-catalog.md`。

## クイックスタート

1. リポジトリを clone する（[前提条件](#前提条件) を参照）。
2. `references/ollama_cluster_config.sample.json` をコピーし、host / model を調整する。
3. 必要なら環境変数に API キーを設定する（`OPENAI_API_KEY`、`ANTHROPIC_API_KEY`、
   `XAI_API_KEY` など）。
4. `status_check` のあと `--allowed-root` 付きで `execute_task` を実行する。

任意の skill / MCP 配線は [インストール](#インストール)、削除は
[アンインストール](#アンインストール) を参照してください。

## 前提条件

| 必要なもの | 用途 |
| --- | --- |
| Git | リポジトリの clone |
| `PATH` 上の Python 3 | CLI、skill 用スクリプト、MCP venv 起動 |
| POSIX shell（`bash`） | `scripts/setup_skill.sh`、MCP 補助スクリプト |
| ネットワーク到達性 | 有料 API やリモート Ollama |
| Docker + Compose | MCP Option B のみ（ローカル Python なし） |
| `pip install openai-codex` | 任意の `codex` プロバイダのみ |

コア CLI は Python 標準ライブラリのみです。日常の CLI 利用に
`requirements.txt` は不要です。

## インストール

### 配信面（1 つ以上を選択）

| 面 | 得られるもの | 使う場面 |
| --- | --- | --- |
| **clone からの CLI** | その場で `scripts/ollama_cluster_manager.py` | 直接実行、CI、手作業 |
| **Agent skill** | Claude Code / Codex / 任意 skills から検出 | skill パッケージを読むエージェント |
| **MCP server** | MCP stdio 上の `status_check` / `execute_task` | MCP 専用クライアント |

これらは加算的です。skill を入れても CLI は置き換わりません。MCP も skill を
置き換えません。*この*リポジトリを Cursor / Grok / Claude で開発するときの
in-repo ルール（`AGENTS.md`、`.cursor/rules`、`.grok/rules`）は、他エージェントの
skills ディレクトリへ portable skill を入れる操作とは別物です。

### CLI（clone のみ）

```sh
git clone https://github.com/nn0cl/llm-cluster-router.git
cd llm-cluster-router
cp references/ollama_cluster_config.sample.json my-config.json
# my-config.json を編集。有料プロバイダ利用時は環境変数に API キーを設定
python3 scripts/ollama_cluster_manager.py status_check --config my-config.json
```

任意: ローカル `codex` プロバイダだけ（ルーターと同じ環境に）:

```sh
pip install openai-codex
```

### Agent skill

`scripts/setup_skill.sh` は **このリポジトリ** を agent の skills ディレクトリへ
配線します。skill 本体はリポジトリルート（`SKILL.md`、`scripts/`、`references/`）
のままです。インストールは別パスへの symlink またはコピーだけを作ります。

```sh
# Claude Code（ユーザ全体） -> ~/.claude/skills/llm-cluster-router
scripts/setup_skill.sh --claude-user

# Claude Code（1 プロジェクト） -> <project>/.claude/skills/llm-cluster-router
scripts/setup_skill.sh --claude-project /path/to/project

# Codex（常にコピー。--mode は効かない）
scripts/setup_skill.sh --codex
# 同等:
python3 scripts/install_skill.py
# コピー先を変える場合:
python3 scripts/install_skill.py --destination /path/to/skills

# 任意の skills ディレクトリ -> <dir>/llm-cluster-router
scripts/setup_skill.sh --target ~/.some-tool/skills

# symlink ではなくスナップショット（Claude / --target のみ）:
scripts/setup_skill.sh --claude-user --mode copy
```

注意:

- Claude と `--target` の既定 `--mode` は `symlink` です。clone の場所を動かさない
  でください。移動・削除すると skill は壊れ、再インストールが必要です。
- `--mode` が効くのは `--claude-user` / `--claude-project` / `--target` のみです。
  **Codex は常にコピー**します（Codex は skills ツリーを独立して読むため）。
- 宛先が既に存在し、このリポジトリへの正しい symlink でない場合、スクリプトは
  上書きしません。先にアンインストールしてから再インストールしてください。
- オプション一覧: `scripts/setup_skill.sh --help`。

### MCP server（任意）

MCP しか話せないクライアント向けです。起動とクライアント `command` の詳細は
[English README の MCP Server](README.md#mcp-server-optional) を参照してください。

```sh
# Option A: <repo>/.venv（初回に作成）
scripts/run_mcp_server.sh

# Option B: コンテナ（ローカル Python 不要）
docker compose run --rm -T mcp-server
```

### 何がどこに作られるか

| 対象 | 成果物 | 典型パス | 作成元 |
| --- | --- | --- | --- |
| Claude skill | symlink またはディレクトリ `llm-cluster-router` | `~/.claude/skills/` または `<project>/.claude/skills/` | `setup_skill.sh` |
| Codex skill | skill ツリーのコピー | `~/.codex/skills/llm-cluster-router` または `$CODEX_HOME/skills/...` | `setup_skill.sh --codex` / `install_skill.py` |
| カスタム skill | symlink またはディレクトリ | `<target>/llm-cluster-router` | `setup_skill.sh --target` |
| MCP venv | 仮想環境 | `<repo>/.venv/` | `run_mcp_server.sh` / `setup_mcp_venv.sh` |
| MCP Docker | Compose ビルドのイメージ（と一時コンテナ） | Docker ローカル | `docker compose ...` |

インストールスクリプトは **API キーや設定ファイルを書きません。** 資格情報は
環境変数（または自分のファイル）に置きます。サンプル設定が home に自動コピー
されることもありません。

## アンインストール

自分が追加した配信経路だけを外します。CLI を clone して使っただけなら、
用が済み次第 clone を削除すれば足ります。

推奨順: skill → MCP 周辺 → クライアント設定 → 秘密情報・手元ファイル →
リポジトリディレクトリ。

### 1. Agent skill

```sh
# Claude ユーザ全体（symlink でも copy でも）
rm -rf ~/.claude/skills/llm-cluster-router

# Claude プロジェクトローカル
rm -rf /path/to/project/.claude/skills/llm-cluster-router

# Codex 既定先（CODEX_HOME や --destination を使った場合は合わせる）
rm -rf "${CODEX_HOME:-$HOME/.codex}/skills/llm-cluster-router"

# --target で入れた場合
rm -rf /path/to/skills-dir/llm-cluster-router
```

- symlink インストール: `rm` はリンクだけを外し、clone は残ります。
- copy / Codex: `rm -rf` はコピーしたツリーだけを消し、clone は消しません。

### 2. MCP 周辺

```sh
# リポジトリルートで: Option A の venv
rm -rf .venv

# 手動でシステム広域に pip した場合（requirements-mcp.txt 相当）:
pip uninstall mcp

# リポジトリルートで: Option B の Compose 後
docker compose down --rmi local --remove-orphans
# 必要なら残ったイメージを確認して削除:
# docker image ls | grep -i llm-cluster-router
# docker image rm <image-id>
```

あわせて、MCP クライアント設定から `scripts/run_mcp_server.sh` や
`docker compose run ... mcp-server` への参照を削除してください。
`run --rm` で起動したコンテナは終了時に消えますが、イメージは残ることがあります。

### 3. 設定・秘密情報・リポジトリ本体

- 不要なプロバイダ資格情報を環境から外す（`OPENAI_API_KEY`、
  `ANTHROPIC_API_KEY`、`XAI_API_KEY`、`SAKANA_API_KEY`、独自の `api_key_env` 名）。
- 手元の設定コピーや allowed root 配下の生成物が不要なら削除する。
- skill / MCP を外したあと、必要ならリポジトリディレクトリを `rm -rf` する。

**グローバルな uninstall スクリプトはありません。** 他プロジェクトの skill や
無関係な Docker イメージを巻き込まないよう、パス単位で消す設計です。

## 構成

- `SKILL.md` – エージェント向け skill 手順。
- `agents/openai.yaml` – OpenAI/Codex 向けメタデータ。
- `scripts/ollama_cluster_manager.py` – 標準ライブラリ CLI とルーティング本体。
- `scripts/mcp_server.py` – MCP 専用クライアント向け配信アダプタ（任意）。
- `scripts/setup_mcp_venv.sh` / `scripts/run_mcp_server.sh` – venv 起動。
- `Dockerfile` / `docker-compose.yml` – Python なし環境向け Docker 起動。
- `references/` – サンプル設定、ツール schema、system prompt、例タスクパッケージ。
- `tests/` – fake client と一時ディレクトリを使った単体テスト。

## テスト

```sh
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest discover -s tests
python3 -m py_compile scripts/ollama_cluster_manager.py scripts/install_skill.py scripts/mcp_server.py
python3 -m json.tool references/ollama_cluster_config.sample.json >/dev/null
python3 -m json.tool references/agent_tool_schema.json >/dev/null
```

## MCP Server（任意）

MCP のみのクライアント向けに、skill の代わりに MCP server として起動できます。
CLI / skill と同じ設定ファイルと `OllamaClusterManager` を使います。

- **Option A:** `scripts/run_mcp_server.sh`（ローカルに Python がある場合）
- **Option B:** `docker compose run --rm -T mcp-server`（Python がない場合）

詳細は [English README](README.md) の MCP セクションを参照してください。

## プロバイダと profile ルーティング

`references/ollama_cluster_config.sample.json` で以下を設定できます。

| プロバイダ | 用途 |
| --- | --- |
| `ollama` | ローカル / LAN の Ollama |
| `openai` | OpenAI Responses API（`OPENAI_API_KEY`） |
| `anthropic` | Claude Messages API（`ANTHROPIC_API_KEY`） |
| `sakana` | Sakana Fugu Responses API（`SAKANA_API_KEY`、model `fugu`） |
| `xai` | xAI Grok Responses API（`XAI_API_KEY`、sample model `grok-4.5`） |
| `codex` | ローカル Codex SDK（`openai-codex`） |

`routing.profiles` で `routing_profile` または `task_complexity` から実行先を
解決します。コスト最小化の原則と各 tier の説明は
`docs/architecture/model-routing-catalog.md` を参照してください。

Sakana Fuguの入力トークンキャッシュはprovider管理です。利用者は
`prompt_cache.policy: "provider_managed"` とstable/dynamic入力データを指定でき、
適用結果はmetadataで報告されます。provider間のfallbackは行いません。

`max_retries` は `0`〜`3`（既定値 `3`）で指定できます。408/425/429、5xx、
タイムアウト、接続失敗は上限付きバックオフで再試行し、選択済みproviderを
別providerやmockへ切り替えません。構造化出力はtask packageの
`response_schema` にJSON Schemaを指定できます。

## 安全性

`execute_task` では必ず `--allowed-root` を渡してください。モデル呼び出し前に
出力パスを検証します。

開発時の調査には `--debug` を指定できます。安全な構造化イベントをstderrへ出力し、
`--log-file path` を併用するとファイルにも保存します。トークン使用量、プロバイダが
返すプロンプトキャッシュ情報、リトライ、request ID、エラー時のスタックトレースを
確認できますが、プロンプト本文・レスポンス本文・認証情報は出力しません。hostに
`pricing`（`input_per_1m`、`cached_input_per_1m`、`output_per_1m`）を設定した場合だけ
コスト推定を行い、未設定時は不明として扱います。

ログ容量は `--log-max-bytes`（既定10MB）と `--log-backup-count`（既定5世代）で
制限できます。

本番運用ではログファイルのサイズ上限・世代数を設定し、推定コストは請求額では
ないことを確認してください。デバッグログは障害調査時だけ有効化し、調査終了後は
無効化します。

## 開発プロセス

本リポジトリは
[llm-project-template](https://github.com/nn0cl/llm-project-template) の
協調開発ストラテジーを適用しています。

- `AGENTS.md` – 全 coding agent 向けの運用契約。
- `docs/collaboration/README.ja.md` – テンプレート全体の日本語ガイド。
- `docs/collaboration/README.md` – テンプレート全体の英語ガイド。
- `docs/collaboration/adoption-guide.md` – 本リポジトリへの適用方法。

機能追加は AT-TDD に従います。受け入れ仕様は `docs/specs/`、計画は
`docs/issues/` と `docs/work-plans/` にあります。

## ライセンス

MIT License, Copyright (c) 2026 dstechnology co., ltd. See
[LICENSE](LICENSE).
