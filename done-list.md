順不同　new->old順

* 無駄なincludeを排除
* defineのところのvar検証をlambda式にすれば前側に引っ張りだして自然な順序にできる
* dolist 的なものを作る
    * range-based for とくっつけようと思ったが、終了判定がoperator==なのでこっちの言って
* istreamをnumberから排除
    * これは面倒杉、いいことあんまりない（tmpfile()になる・・）
