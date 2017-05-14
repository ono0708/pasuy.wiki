# haskellの分散レコメンデーションエンジン開発クラブ

## Ranking.hsの使い方
入ってくるMap(list)はこんな感じを想定

` score_map = fromList [(1001,[(1,5),(2,4),(3,3)]),(1002,[(1,2),(2,3),(3,3)])]`

使い方は

` result = calc_rank score_map`