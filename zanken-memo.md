# important
* 構文実装
    * native macroを使う
    * do実装
        * named letへの変換(interpreted?)
        * named letは、先にframe積んでset!するのを足せば終わる
* traditional macro
    * lambda 構文みたいに macro-function 構文とか
    * defmacro は (define hoge (macro-function ()) に展開されればよい
    * もしくは function->macro! とか・・
* R5RS macro
* keyword の整理
* 数値操作
    * 基本的には破壊的な変更をするメンバ関数で実装
    * "+=" 的なものだけ用意
* set! は unbound な所に入れようとするとエラーを吐かないといけない
    * 今の VM::set が、失敗した時に local_set に落とすのが間違っている
    * あと名前変えよう
* #\<文字> では、次に来るのは明確にdelimiterでないといけない・・というルールがある
    * あと、文字名指定は case-insensitive

# cleanup
* evalの式解析でnullpを使っていく
* Lisp_ptrはexplicit外していいかも
* 組み込みマクロ expand-define で関数定義のdefineを展開する
* 効率的な組み込みマクロのため、&whole パラメータを実装する
    * 関数呼び出しでも常に入ってくる実装になりそうだが・・
* syntaxも関数ポインタにしちゃう？
    * というより、macro-call の一種として &whole の一引数で呼ぶvariantを用意する
    * whole-function が必要・・
    * functionもmacroもwholeやるなら、どっちにもデフォルトの機能としてwholeのせちゃうのがいいか？
        * 引数を0個にして余計に積まないように、そんなにひどい効率悪化にはならないはず
    * wholeパラメータ名をarginfoに置く。nullならwholeをbindしなければよい
        * 組み込み関数とかで設定できるように
        * arginfo parserを後々拡張
* builtin_whole のようなファイルを作って、色々まとめる。
    * ジャンル毎に分割
    * eval.cc も syntax とかの名前で

# gcc 4.7
* non-static initializer を適用
    * Function::Arginfo など
* delegate constructor
* testコードでの 文字列からread/evaledした状態への変換について、ユーザ定義リテラルを使う。
    * 文字列からstring/symbolのどっちにするかで使ってもいいかも

# 優先度低
* std::string排除計画。
* inline関数はヘッダでinline宣言しとく
* デバッグ関数に attribute cold を付けて回る遊び
* 全ての評価式を一気にcode stackに入れる必要はない
    * 評価式 -> VM命令 -> 残り評価式 -> ...  と持っておくとか
    * 一端逆順に全部取り出す begin 対策として・・
    * *lazy expand* とでも呼ぶか
* VM stackの内部vectorを見せちゃって、任意に書き換えられるように
    * quasiauote とかの効率化
* quasiquoteの引数回収の仕組みを、同等のnative callと同じにしてソースを減らしたい
* lambdaが作られなかった場合の環境をきちんとdelete
    * VM側で管理できる
        * lambdaが出来なかった: 捨てていい
        * lambdaが出来た: その上の環境まで全部捨てられなくなる
    * VMにフラグがあればいいはず。環境といっしょにframe historyで管理すれば・・
    * 環境のchainをshared_ptr<>なんかで扱う手も
        * Envの再定義が必要
        * multithreading には適しているはず
* stackの中身をやっぱりdequeにする
* 型名の命名規約を統一する
* gcov対応
* undefined/uninitialized な値の初期化をサボる
* autoconfでfmemopenまわりを判定して代わりのコードを入れられるように
* autoconf で __cplusplus を見てC++0xコンパイラ判定
* このwikiをorg-modeにする
* -Winlineつけてコードサイズを調整
* やっぱり-Wswitch-enumをやめる？
* 実行時に使うシンボルは毎回internするんじゃなくて、どこかglobalなところに初期化時に置く
    * シンボルテーブルの初期化時に与えたり・・
    * 昔のように、keyword.hhを(builtin_keyword.hhとかして)復活させ、"install_builtin_keyword()"とかするか
* char-ready?
  * 基本は、O_NONBLOCK付加→fgetc(3)→ungetc(3)→O_NONBLOCK除去
  * unlocked_stdio を使用してスレッド競合で止まる可能性も除去しないといけない？
    * マルチスレッドをサポートするなら、だが
    * ftrylockfile(3)
* ungetc + fflush() ????
  * 未定義の動作だが、Linuxではungetc()の成功率を上げられる？
* cons list を C++ iterator で回せるように
  * proper list かどうかはユーザ頑張れ方針でいいか
* function_traits的なものを使った簡単な組み込み関数実装
* R5RSの例に沿った数の実装
* replをevalで扱う
* wchar_t 化
* (どうせ)文字の大小無視比較は環境依存