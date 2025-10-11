## 前提
`docker-compose up` 実行済み

## 手順
以下のコマンドを実行

`docker exec -it flask_test pytest -s --cov=src --cov-report=term-missing`