* 構文実装
    * define-syntaxでやってる内容を、C++ソースで表現するのが簡単か？
* lexical closure
    * envをコピーして積む実装が出来、定数の持ち運びはできるようになった
    * spagetthi stack 的にenvをつなぐほうが後々やりやすいかも
* traditional macro
* R5RS macro

## cleanup
* evalの式解析でnullpを使っていく

## gcc 4.7
* non-static initializer を適用
    * Function::Arginfo など
* delegate constructor

## 優先度低
* std::string排除計画。
* inline関数はヘッダでinline宣言しとく
* デバッグ関数に attribute cold を付けて回る遊び

