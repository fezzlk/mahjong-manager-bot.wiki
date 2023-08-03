
![ER Diagram drawio](https://github.com/fezzlk/mahjong-manager-bot/assets/38426468/faa07126-ee1c-47d9-a78e-113ad5db76c5)

### User
LINE ユーザーアカウントに対応
| カラム名       | システム上の型 | 説明                                                     |
| -------------- | -------------- | -------------------------------------------------------- |
| line_user_id   | str            | LINE ユーザー ID                                         |
| line_user_name | str            | LINE ユーザー名                                          |
| mode           | str           | モード（現在は待機モードのみ）                       |
| jantama_name   | str            | 雀魂ユーザー名（別でJantamaAccountを設け、廃止する予定） |

### Group
LINE グループ（トークルーム）
| カラム名      | システム上の型 | 説明                                                 |
| ------------- | -------------- | ---------------------------------------------------- |
| line_group_id | str            | LINE グループ ID                                     |
| mode          | str           | モード（待機モード、点数入力モード、チップ入力モード、チップ完了モード） |

### Hanchan
1半荘の結果

| カラム名         | システム上の型 | 説明                                            |
| ---------------- | -------------- | ----------------------------------------------- |
| line_group_id    | str            | 半荘結果を入力したLINE グループ ID              |
| raw_scores       | Dict[str, int] | key に line_user_id, value に素点をもつDict         |
| converted_scores | Dict[str, int] | key に line_user_id, value に計算後の点数をもつDict |
| match_id         |                | 所属する match の _id                           |
| status           | int            | 0: 無効, 1: 稼働中（点数入力中など）, 2: アーカイブ |

### Match
その回の対戦結果。複数半荘の累計結果。

| カラム名      | システム上の型 | 説明                                                         |
| ------------- | -------------- | ------------------------------------------------------------ |
| line_group_id | str            | 半荘結果を入力したLINE グループ ID                           |
| status        | List[int]      | 0: 無効, 1: 稼働中（次回半荘追加対象）, 2: アーカイブ(精算実行済み） |
| tip_score              |        Dict[str, int]        | key に line_user_id, value にチップ増減分をもつDict  |
| created_at              |        datetime        |        作成日時         |

### Group Setting
LINEグループごとのレート等の設定

| カラム名      | システム上の型 | 説明                                                         |
| ------------- | -------------- | ------------------------------------------------------------ |
| line_group_id | str            | 対象 LINE グループ ID                           |
| rate        | int      | レート(rate * 10 * ポイント = 円) |
| ranking_prize              |        List[int]        |  順位点(1着、2着、3着、4着)         |
| tip_rate              |        int        |    チップレート(円)       |
| tobi_prize              |        int        |    飛び賞(ポイント)       |
| num_of_players              |        int        |   人数        |
| rounding_method              |        int        |    端数計算方法(1: 3万点以下切り上げ/以上切り捨て, 2: 五捨六入, 3: 四捨五入, 4: 切り捨て, 5: 切り上げ)       |


### 編集方法
Draw.io を開き、ファイルを開くからGitHubを選択。以下ファイルを選択

https://github.com/fezzlk/mahjong-manager-bot/blob/main/ER%20Diagram

