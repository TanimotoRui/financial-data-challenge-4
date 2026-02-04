# financial-data-challenge-4

生成AIを活用した金融データコンペ向けの作業用リポジトリです。

## 構成
- `notes/`: 競技情報やメモを置くローカル専用ディレクトリ（中身はgit管理外）
- `tests/`: 最低限のテスト（CIの動作確認用）
- `pyproject.toml`: Pythonプロジェクトの最小設定
- `.github/workflows/ci.yml`: GitHub Actionsの最小CI

## 使い方
- ローカルメモは `notes/competition.md` に追加
- uvで依存関係を準備: `uv sync --group test`
- CI動作確認: `uv run pytest`