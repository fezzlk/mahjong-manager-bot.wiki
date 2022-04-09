## Token の取得
- LINE Bot アカウントに `_token` と送信
- 返答メッセージをそのままコピー (`JWT hogefuga~`)

## API リクエストの送信
- URL: LINE Bot アカウントに `_url` と送信
- Header: {"Authorization": [取得したToken]}

### エンドポイント一覧
現在全てのapiで管理者権限が必要です。
環境変数 `ADMIN_LINE_USER_ID_LIST_JSON` に LINE ID が含まれているユーザーのみ使用可能となります。

- ユーザー全件取得
   - GET `/_api/users/all`
- 半荘全件取得
   - GET `/_api/hanchans/all` 
- 対戦全件取得(a match has many hanchans)
   - GET `/_api/matches/all`
- グループ全件取得
   - GET `/_api/groups/all`
- 設定全件取得
   - GET `/_api/configs/all`