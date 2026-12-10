# Kaggle Projects

Kaggleのコンペティションやデータ分析の学習用リポジトリ。

## Projects

| 名前 | コンペ | 状態 |
| -- | -- | -- |
| [Titanic](./titanic/README.md) | Titanic - Machine Learning from Disaster | 未着手 |


## 実行環境
- OS: Windows
- Python: 3.12
- Package manager: uv
- Editor: VS Code
- Version control: Git

### ディレクトリ構成
```text
kaggle-projects/
├── 各コンペ/
│   ├── notebooks/
│   │   └── ?.ipynb
│   ├── (data/)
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