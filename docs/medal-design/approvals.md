# メダル承認・例外の記録

規約（MASTER-PROMPT.md）の例外承認と、個別の画像の承認を記録する。規約そのものの改訂は CHANGELOG.md に記録する。

## 2026-12-11（承認者：よしたけ）
| 対象 | 決定 | 内容 |
|---|---|---|
| special/assist | 承認 | 左のパサーの胸の文字を ALVARK から AZUMARK に局所変更。字の高さ・位置・色・傾きは維持し、7文字に収めるため文字幅を約0.81倍に詰めた。変更範囲は300px版の (59,190)〜(90,208) のみ。SHA-256 a1e0e64e8796… |
| bronze/silver/gold/platinum の home-away、special/birthday、special/christmas-game | 例外承認（現状維持） | 外接矩形が (12,16,288,331)／christmas-game は (12,17,288,330) で、標準より上下約4px小さい。縦横比を保ったままでは両軸を一致させられないため、現状を維持する |
| unit-clear 16点 | 方針決定 | SVG再作図版は不採用。candidate/g1-u1.png を土台に、承認一覧（references/approved-unit-sheet.png）へ近づける修正を GP に依頼する。代表2点（中1・中2の Unit1）の承認後に番号を展開する |
| no-look | 確認 | 顔・視線は左、腕・ボールは右で正しい。変更なし |
| mvp 4階級・full-court・game-plan | 維持 | 画質を落とさない圧縮では30KB目安に近づかないため、そのまま維持（100KB以内）。原画の解像度不足（約265×290px）は今後の課題 |
