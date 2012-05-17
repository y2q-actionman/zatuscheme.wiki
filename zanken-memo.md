* begin実装とmulti line eval
* lexical closure

## cleanup
* stackとenvは一緒
* evalの式解析でnullpを使っていく

## gcc 4.7
* non-static initializer を適用
    * Function::Arginfo など
* delegate constructor

## 優先度低
* std::string排除計画。
* inline関数はヘッダでinline宣言しとく
* test/ では前ヘッダ一発読み込みでも用意。それをprecompile..
* デバッグ関数に attribute cold を付けて回る遊び

