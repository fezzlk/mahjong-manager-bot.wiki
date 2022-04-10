
![ScreenShot 2022-04-10 12 30 16](https://user-images.githubusercontent.com/38426468/162600301-d2e0b61c-54aa-4388-b076-9d206a477f8f.png)

### User
LINE ユーザーアカウントに対応
| カラム名       | システム上の型 | 説明                                                     |
| -------------- | -------------- | -------------------------------------------------------- |
| line_user_id   | str            | LINE ユーザー ID                                         |
| line_user_name | str            | LINE ユーザー名                                          |
| mode           | enum           | 入力モード（現在は待機モードのみ）                       |
| zoom_url       | str            | zoom URL                                                 |
| jantama_name   | str            | 雀魂ユーザー名（別でJantamaAccountを設け、廃止する予定） |

### Group
LINE グループ（トークルーム）
| カラム名      | システム上の型 | 説明                                                 |
| ------------- | -------------- | ---------------------------------------------------- |
| line_group_id | str            | LINE グループ ID                                     |
| mode          | enum           | 入力モード（現在は点数入力モード、待機モードの二つ） |
| zoom_url      | str            | zoom URL                                             |

### Hanchan
1半荘の結果

戦績表示の際は status=2 の半荘が対象になる

| カラム名         | システム上の型 | 説明                                            |
| ---------------- | -------------- | ----------------------------------------------- |
| line_group_id    | str            | 半荘結果を入力したLINE グループ ID              |
| raw_scores       | Dict[str, int] | key を line_user_id, value に素点をもつ         |
| converted_scores | Dict[str, int] | key を line_user_id, value に計算後の点数をもつ |
| match_id         |                | 所属する match の _id                           |
| status           | int            | 0: 無効, 1: 稼働中（点数入力中など）, 2: 完成形 |

### Match
その回の対戦結果。複数半荘の累計結果。

戦績表示の際は status=2 のみが対象になる。

| カラム名      | システム上の型 | 説明                                                         |
| ------------- | -------------- | ------------------------------------------------------------ |
| line_group_id | str            | 半荘結果を入力したLINE グループ ID                           |
| hanchan_ids   | List[int]      | status=2の半荘のリスト（本来は不要、廃止予定）               |
| status        | List[int]      | 0: 無効, 1: 稼働中（半荘追加可能）, 2: 完成形(精算実行済み） |
| created_at              |        datetime        |          初回半荘登録日時                                                    |

### Config
設定。LINEユーザー用の設定とLINEグループ用の設定それぞれ存在する。

システム内でデフォルト値を保持し、それを Config レコードで上書きする形で運用している。（将来的には一般的な方法に変更するかも）
| カラム名  | システム上の型    | 説明                                                              |
| --------- | ----------------- | ----------------------------------------------------------------- |
| target_id | str               | 対象のLINEユーザーのline_user_idまたはLINEグループのline_group_id |
| key       | str(enumにしたい) | 設定項目名                                                        |
| value          |     str              |       設定値                                                            |
