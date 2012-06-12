* quasiquote
    * 将来的に、引数回収の仕組みをnative callと同じにしてソースを減らしたい
* 構文実装
    * define-syntaxでやってる内容を、C++ソースで表現するのが簡単か？
* traditional macro
* R5RS macro

## cleanup
* evalの式解析でnullpを使っていく
* VM内部に触るインターフェースが不均一

## gcc 4.7
* non-static initializer を適用
    * Function::Arginfo など
* delegate constructor

## 優先度低
* std::string排除計画。
* inline関数はヘッダでinline宣言しとく
* デバッグ関数に attribute cold を付けて回る遊び
* 全ての評価式を一気にcode stackに入れる必要はない
    * 評価式 -> VM命令 -> 残り評価式 -> ...  と持っておくとか
    * 一端逆順に全部取り出す begin 対策として・・
* VM stackの内部vectorを見せちゃって、任意に書き換えられるように
    * quasiauote - dotlist とかの効率化

