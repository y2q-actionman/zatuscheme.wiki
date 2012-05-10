* define実装

## cleanup
* inline関数はヘッダでinline宣言しとく
* 無駄なincludeを排除
* defineのところのvar検証をlambda式にすれば前側に引っ張りだして自然な順序にできる
* stackとenvは一緒
* test/ では前ヘッダ一発読み込みでも用意。それをprecompile..
* string::compare -> strcmp()

## gcc 4.7
* non-static initializer を適用
    * Function::Arginfo など
* delegate constructor

***

# done
* dolist 的なものを作る
    * range-based for とくっつけようと思ったが、終了判定がoperator==なのでこっちの言って

## やらなかった
* istreamをnumberから排除
    * これは面倒杉、いいことあんまりない（tmpfile()になる・・）
