アプリで使用するpythonパッケージやライブラリを新たに追加する際の手順

# 手順
- python 3系をインストール

## venv の用意（必須ではないが推奨）
- virtual envの作成
  - `$ python -m venv mmvenv`
  - Windows(powershell)
    - `$ Set-ExecutionPolicy RemoteSigned -Scope CurrentUser -Force` (Only first time)
    - `$ python -m venv mmvenv`
  - Windows(Command)
    - `$ python -m venv mmvenv`
- virtual envの適用

    - `$ source mmvenv/bin/activate`

- Install dependencies
