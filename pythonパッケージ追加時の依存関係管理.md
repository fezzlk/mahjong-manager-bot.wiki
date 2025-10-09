アプリで使用するpythonパッケージやライブラリを新たに追加する際の手順

# 手順
## 事前にpython 3系環境を用意（すでにある場合はスキップ）
- python 3系をインストール
- venv の用意（必須ではないが推奨）
  - `$ python -m venv mmvenv`
  - Windows の場合 powershell で事前に以下を実行
    - `$ Set-ExecutionPolicy RemoteSigned -Scope CurrentUser -Force`    - `$ python -m venv mmvenv`
  - virtual envの適用
    - `$ source mmvenv/bin/activate`

## 依存関係管理
- requirements.in にパッケージを追加
- pip-tools をインストールし、pip-compile を実行
```
pip install pip-tools
pip-compile requirements.in
```
- 生成された requirements.txt と requirements.in をプッシュ
