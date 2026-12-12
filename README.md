# Kaggle Projects

Kaggleのコンペティションやデータ分析の学習用リポジトリ。

## Projects

| コンペ | 内容 | 結果 |
| -- | -- | -- |
| [Titanic](./titanic/README.md) | 乗員が生存するかを分類 | ─ |

## 実行環境
- OS: Windows
- Python: 3.12
- パッケージ管理: uv
- エディタ: VS Code
- バージョン管理: Git

### ディレクトリ構成
```text
kaggle-projects/
├── 各コンペ/
│   ├── notebooks/
│   │   └── ?.ipynb
│   │
│   ├── pyproject.toml
│   └── uv.lock
└── README.md
```

## 手順
1. Kaggleでデータ分析・実験
2. Notebookをローカルに保存
3. 必要に応じてローカルで動作確認
4. Gitで変更履歴を管理

## その他
- 各コンペの環境は独立して管理する。
- データセットや大容量ファイルはGit管理対象外とする。
- 実験結果はNotebookやCSVに記録する。