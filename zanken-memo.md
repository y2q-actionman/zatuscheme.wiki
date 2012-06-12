* quasiquote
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
* symbolにkeywordか否かの判定結果をあらかじめ持たしてしまおう
    * to_keyword() を縮めても問題なくなる？
* variadic template で固定長リストマッチ
* native func で既定数引数を取り出す仕組み
    * sta::array ?
* 全ての評価式を一気にcode stackに入れる必要はない
    * 評価式 -> VM命令 -> 残り評価式 -> ...  と持っておくとか
    * 一端逆順に全部取り出す begin 対策として・・
* VM stackの内部vectorを見せちゃって、任意に書き換えられるように
    * quasiauote - dotlist とかの効率化

