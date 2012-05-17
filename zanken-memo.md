* begin実装とmulti line eval
* lexical closure

## cleanup
* stackとenvは一緒
* string::compare -> strcmp()
* evalの式解析でnullpを使っていく

## gcc 4.7
* non-static initializer を適用
    * Function::Arginfo など
* delegate constructor

## 優先度低
* std::string排除計画。
* inline関数はヘッダでinline宣言しとく
* test/ では前ヘッダ一発読み込みでも用意。それをprecompile..
* 文字列定数を返すやつ(stringify())はconstexprにしてヘッダに追い出せる
    * 追い出すとコンパイル負荷はあがるが、バイナリサイズは減らせる
    * デバッグ用の不要な文字列が組み込まれなくなる。
* デバッグ関数に attribute cold を付けて回る遊び

