# CLAUDE.md

**チャットはすべて日本語で行うこと**

AI 運用の single source of truth。`AGENTS.md` はこのファイルへの symlink。

## プロジェクト概要

計算ドリル PDF 生成ツール群。CLI(`backend/nuts_calc_tex.py`、Python + LaTeX)と、共通の Flask バックエンド(`backend/app.py`)を利用する Web UI フロントエンド `frontend/web`(HTML/CSS(Sass)/JS のみの軽量な日本語専用静的サイト)がある。issue #88 でリポジトリ構成を `backend/` + `frontend/{spa,web}` に再編し、CLI・Flask・テストを `backend/` に集約した(当初は `frontend/spa` という React/Vite 製のもう1つのフロントエンドも存在したが、issue #233 で削除され `frontend/web` が唯一の Web UI フロントエンドになった)。旧 ReportLab CLI `nuts_calc.py` は issue #232 で削除され、`nuts_calc_tex.py`(7つの互換コマンドとLaTeX専用の分数・混合・比較・数論・変換系を合わせた計20コマンドを実装)が唯一の CLI になった(`NUTS_CALC_RENDERER=latex` が既定かつ唯一到達可能。切り替えの仕組み自体は将来の別レンダラー追加に備えて維持)。`ope --result-max` は全式形式の最終結果を上限制約でき、2年生Webメニューの発展足し算では答えを1,000以下にするため利用する。

**解消済みの既知の欠陥**: `frontend/spa/package.json` に `i18next`/`react-i18next`/`i18next-browser-languagedetector`/`i18next-http-backend` が不足し `npm run build` が失敗していた問題は解消済み(2026-08-12 実機再確認、`npm install && npm run build` 成功)。`frontend/spa` 自体は issue #233 で削除済み(履歴上の事実)。

**解消済みバグ**: 旧 `100masu.py:158` の `ini.intermediate` 未定義参照バグ(`ope` 以外の全コマンドが `NameError` で失敗)は、`nuts_calc.py`(旧 ReportLab CLI、issue #232 で削除)への移行時に `args.intermediate` へ修正済み(履歴上の事実)。

**解消済み(issue #232)**: `backend/tests/test_nuts_calc_init.py` の9件の既知 stale 失敗(`nuts_calc.py` の一部バリデーションが `exit()` から `exit(1)` に修正された(issue #37)後、テスト側の期待値が更新されないまま残っていたもの)は、`nuts_calc.py` 本体とともにこのテストファイル自体が削除されたことで解消した(修正ではなく削除による解消)。詳細: `docs/L2_development/test.md`。

## Custom / Command の使い分け（AI向けルール）

- task.md: ドキュメント変更を伴う実装に特化。issue 自動生成〜実装〜ドラフト PR 作成まで。docs/* は変更しない。
- patch.md: ドキュメント変更を伴わない軽微な修正に特化。issue/PR 不要。branch + commit → ユーザーが main へマージ。スコープが広がった場合は /task へエスカレーション。
- docs-sync.md: git diff を事実として docs を最小更新し、ドラフト PR を公開する。HARD STOP 時は /init-docs を要求して終了する。
- init-docs.md: repo の実態把握と設計ドキュメント再構築。重い初期化。docs-sync が説明不能になった時点でここに戻る。

## Local Tooling Environment

Observed by /init-docs (2026-09-02, standalone mode):
- gh: 2.98.0
- gh auth: logged in to github.com as ontheroadjp (ssh protocol, scopes: admin:public_key, gist, read:org, repo)
- node: v24.16.0 (via mise: `~/.local/share/mise/installs/node/24/bin/node`)
- npm: 11.13.0 (same mise install)
- Node runtime manager hints: no repo-local `.nvmrc`/`.node-version`/`.tool-versions`/`mise.toml` found; node/npm resolved from the user's global mise install, not a repo-local pin. `frontend/web` requires Node.js for Vite; the Python CLI additionally requires `lualatex`(default) or `pdflatex`.
- `nuts_calc_tex.py` の既定エンジンは日本語対応の `lualatex` で、`lualatex` binary、`luaotfload`、`Noto Sans CJK JP` が必要。`pdflatex` は `NUTS_CALC_TEX_ENGINE=pdflatex` で選択できる(`backend/nuts_calc_tex.py:1158-1209`)。

Notes:
- If `gh` operations fail with API schema or compatibility errors, check `gh --version` first. Prefer upgrading `gh` when possible; if upgrading is impossible, use an equivalent `gh api` REST call or GitHub Web UI for the affected operation.
- Before npm operations, run `node --version` and `npm --version` to confirm Node.js and npm are available in the current shell. This also initializes Node.js in lazy-loaded runtime manager environments such as nvm.
- Do not install or upgrade `gh`, Node.js, or npm automatically without explicit user confirmation.

## Python Environment

- All CLI/Flask code lives under `backend/` (moved there from the repo root and `web/backend/` in issue #88); run these commands with `backend/` as the working directory.
- No lock file, `requirements.txt`, or `pyproject.toml` exists. The CLI (`nuts_calc_tex.py`) has zero pip dependencies; the web backend needs `Flask`/`Flask-Cors`; the test suite needs `pytest` and `pytest-xdist`. Install via `pip install flask flask-cors pytest pytest-xdist` (see `README.md`).
- repo-local `venv/` has Python 3.12.3, Flask 3.1.3, Flask-Cors 6.0.5, and pytest 9.1.1.
- `cd backend && python3 -m pytest -q` passes all 1107 tests as of 2026-09-02; `backend/pytest.ini` uses pytest-xdist `-n auto`. Issue #297 removed the legacy subprocess-path tests. See `docs/L2_development/test.md`.
- `nuts_calc_tex.py` requires `pdflatex`/`lualatex` on `PATH`; its `pdflatex`-dependent CLI tests auto-skip when it's absent. Its `vendor/texmf` lookup is resolved relative to its own file location (`backend/vendor/texmf`), so it required no code change when `backend/` was introduced in issue #88. Its optional `lualatex` engine adapter (see Local Tooling Environment above) has its own `lualatex`-gated tests (`backend/tests/test_nuts_calc_tex_lualatex_engine.py`, plus pure-Python adapter-selection tests in `test_nuts_calc_tex_engine_adapter.py` that need neither binary) that auto-skip the same way when `lualatex` is absent.

## Web Frontend Environment (`frontend/web`)

`frontend/web` shares the same `backend/app.py` Flask API (issue #88). It was originally one of two independent frontends alongside `frontend/spa` (a React SPA); `frontend/spa` was removed in issue #233, leaving `frontend/web` as the sole Web UI frontend.

- `frontend/web` (lightweight static multi-page site — `index.html`/`catalog.html`/`preset.html` — Vite + Sass + KaTeX, Japanese only): `npm run build` succeeds (verified 2026-09-02, Vite 8.2.1, 3 HTML entries). Its three `node:test` files are run directly and 72 tests passed; no npm test/lint scripts are configured. Its `preset.html` detail screen calls `POST /generate-problems` for live previews.

<!-- BEGIN core-toolkit-for-claude (install.sh) -->
# AGENTS.md

このファイルは AI 運用の起点となる情報をまとめる。AI エージェントがこのリポジトリで作業する際はここを先に読む。
指示がない限り日本語で対応すること。

## リポジトリ情報の起点

- 調査は `docs/.ai/repo.profile.json` と実コードから始め、`primary_docs.investigation` が指す `docs/design_decisions.md` があれば必要箇所を読む。旧文書を指す場合も旧文書は起点・同期対象にせず /rebuild-docs を案内する。
- 保存基準は「コードから分からないか」。複数ファイルにまたがる設計判断と理由、却下案、外部ツール・サービスの制約、コードにないセットアップ手順だけを設計判断文書に残す。局所的な理由はコード近傍へ。L0・候補キュー・機械用 profile は各専用手順で扱う。
- `README.md` は人間向けの入口であり、起動時に必ず読む必要はない（必要な場合のみ参照する）。

## インストール済み toolkit 資産の参照

workflow や skill 内の `commands/<name>.md`・`templates/<name>.md`・`playbooks/<name>.md`・`principles/<name>.md`・`scripts/`・`hooks/lib/session-paths.sh` は toolkit 資産を指す。対象リポジトリの `.toolkit/` を起点に読む（例 `.toolkit/commands/<name>.md`）。委譲先にも同じ起点を渡す。

`playbooks/`（作業の種類ごとの進め方）と `principles/`（設計判断の基準）も、`commands/` と同じ階層にある。`/task`、プランを比べる `/task-manager`、`/review-merge` のレビュアー、`/mtg` が、それぞれ `principles/INDEX.md` から選んで読む（Playbook は `/task` のみ）。

対象リポジトリ自身の `commands/` は toolkit 仕様として扱わない。テンプレートは `.toolkit/templates/`（`issue.md` / `pr.md` / `readme.md` / `log_ai_mistakes.md` / `log_workflow_stops.md`）。

## Custom / Command の使い分け（AI向けルール）

**方針や実装境界の対話的検討は `/mtg`、それ以外の単一・複数（1〜3件）issue 実装は直ちに `/work` を呼ぶこと。** ユーザーが `/work-host` を明示した場合を除く（AI の判断では選ばない）。各コマンドの詳細仕様は該当 `commands/<name>.md` を正本とする。

| コマンド | 役割・呼び出し境界 |
|---|---|
| `/work` (`work.md`) | 1〜3 issue の唯一の実装入口。atomic preflight・routing・最終 cleanup を所有。worker とレビュアーは必ずコンテナで動かす（issue 番号は省略可） |
| `/work-multi` (`work-multi.md`) | 並行セッション用の隔離 worktree 入口（全並行セッションで使用）。中身は `/work` と同一 |
| `/work-multi-auto` (`work-multi-auto.md`) | `/triage-issues` が提示した上位5件からユーザーが選んだ1〜3件を、`/work-multi`（`--no-worktree` 指定時は `/work`）で実装して終了する入口 |
| `/work-host` (`work-host.md`) | 復旧用。issue 1件を確認から merge・close までホストだけで完了する独立した入口（ユーザーの明示指示のみ。Docker と `/work` に依存しない） |
| `/mtg` (`mtg.md`) | `agenda` issue の人間主導の対話・議事録。`/new-issue` や close は人間の明示指示のみ |
| `/new-issue` (`new-issue.md`) | 任意の pre-`/work` 入口。アイデアから整形済み issue を作成（実装は行わない） |
| `/triage-issues` (`triage-issues.md`) | open issue を現状と照合し、着手できる上位5件を実装順に、不要な issue を別枠のクローズ候補として提示する入口（クローズは承認後のみ。実装は行わない） |
| `/how` (`how.md`) | 仕組み・実行フロー・置き場所を実コードから解説する read-only 調査（`/work` 非経由） |
| `/why` (`why.md`) | 設計理由・経緯を commit・PR などの記録から答える read-only 調査（`/work` 非経由） |
| `/task-manager` (`task-manager.md`) | `/work` から accepted issue（1〜3件、または issue 番号のない1件の作業）を受け、承認の中継・push・PR 作成・レビュー・merge を行う internal orchestrator（直接起動しない） |
| `/task` (`task.md`) | すべての実装に使う唯一の実装フロー。`/task-manager` が起動するコンテナ worker が実行し、handoff を返す |
| `/review-merge` (`review-merge.md`) | 単発 read-only PR レビューと approve 後の squash merge・`close-issue` の正本。CI・merge・`main` 同期の共通手順も所有（`/work` 非経由） |
| `/close-issue` (`close-issue.md`) | issue および全 sub-issue が closed な親 chain を close するスタンドアロン入口（`/work` 非経由） |
| `/docs-sync` (`docs-sync.md`) | git diff を事実として docs を最小更新（記録対象がなければ変更なし） |
| `/init-docs` (`init-docs.md`) | profile と設計判断文書を初期化。既存 L0 は一切変更しない |
| `/rebuild-docs` (`rebuild-docs.md`) | 肥大化・陳腐化した `docs/` を L0 保護・承認付きで整理し `/init-docs`（doc-only）で再正規化するスタンドアロン入口 |
| `/concept-maker` (`concept-maker.md`) | `docs/.ai/l0_candidates.md` からユーザー承認付きで L0 へ追記し、PR 経由で merge する唯一の経路 |

## 重要な設計原則

- **配布資産の原則**: 本リポジトリを SSOT とし、対象リポジトリへ symlink 配布する（ユーザー全体設定は `install_global.sh`）。
- **L0（`docs/L0_concept/`）は 100% ユーザー管理**: AI の直接編集禁止。追記は `/concept-maker`（承認付き）のみ、`/init-docs` は未存在時の初回作成のみ。
- **実装経路は1つ**: 規模や docs 変更の要否にかかわらず、実装は issue に紐づけて `/task` で行う（`agenda` → `/mtg`）。ユーザーが `/work-host` を明示した場合を除く。
- **task のコミット形式**: `<type>(#<issue number>): <short description>`（Conventional Commits）。
- **安全・事実優先**: ワークスペース退避は stash（破壊的操作禁止）。`git diff` が事実であり、AI の要約は補助情報。
- **承認済みプランからの逸脱（Phase 1 の実装中のみ）**: 実装中に承認済みの方法・範囲・完了条件に従えない場合は、事後報告せず停止して再承認を得る。Phase 2 以降の異常とリポジトリ外操作は再承認ではなく停止して報告する（`commands/task.md` 参照）。規模・難しさ・リスクは黙って代替する理由にならない。ユーザー決定はプランと PR 本文に記録し、逸脱・未達は PR 本文と最終報告の先頭で事実どおり報告する。

## リポジトリへの操作ルール（必須）

### ファイル編集・追加・削除の操作
**ファイルを編集・追加・削除する際は、必ず `/work` を実行すること。** 直接編集は禁止。ユーザーが `/work-host` を明示した場合は、その手順で編集する。

### 一時ファイルの作成
一時ファイルは原則 `/tmp/claude-code-kit/$SESSION_ID/` 配下のみに作成する（`/tmp` 直下は禁止、削除は OS の `/tmp` ポリシーに委ねる。Stop hook は完了時に state 領域のみ削除する）。永続成果物は作業計画で明示したリポジトリ内パスに置く。

### 安全性が実行時変数に依存する危険操作（resolve-then-embed）
`rm` 等の危険操作の対象パスが shell 変数に依存する場合、変数参照のまま実行せず2段階に分ける（`hooks/auto-approve-readonly.sh` の静的判定のため）:
1. **解決ステップ**: 値を得る read-only コマンド（例: `echo "$SESSION_APPROVED"`）を実行する。
2. **実行ステップ**: 得た値を変数ではなく**リテラル文字列**で次コマンドに埋め込む（例: `rm -f "<絶対パス>"`）。

### 絞り込み読み（citation-based narrowed read）の検証
`docs/design_decisions.md` 等の大きい集約 doc は全文 Read せず、見出しを Grep で特定してから該当範囲のみ読む。citation（`根拠: <file>:<line-range>`）や見出し grep に基づく絞り込み読みでは、読み取った内容が期待する目印（見出し・関数名・キーワード等）を実際に含むか確認してから信頼する（stale citation 対策）。含まれない場合は Glob/Grep で再検索または全文 Read にフォールバックし、起点 doc が古い可能性を報告する。

### /work フロー対象外の操作（git 管理操作）
以下は実行前に理由を説明し、ユーザーの明示的な確認を取ること:
- git 履歴の書き換え（`filter-repo` / `filter-branch` 等）
- `git push --force`
- ブランチの強制削除（`git branch -D`）
- その他、不可逆または共有状態に影響する git 操作
<!-- END core-toolkit-for-claude (install.sh) -->
