前提
* codes stack
* values stack
* env chain

***

1. S式をcodesに積んだところからスタート
2. `(let ((code (pop codes))) (case (tag code) ...))`
    * self-evaluating: valuesに積む。おわり
    * symbol: envから引いてvaluesに積む。終わり
    * list: リストの中身をcodes stackに展開する
        * 最初に、特定のVM命令を積む
        * リストの中身を順に積んでいく
            * `(top) 引数2 -> 引数1 -> 命令 (bottom)`
        * 後はtopから順に評価していく（元の式から見れば、右から順に評価される）
        * 特定の評価順序がある場合は、それに応じた展開をする
    * VM命令-関数呼出: 引数はvaluesから回収
    * VM命令-macro: マクロ展開した結果がvaluesにあるとして、それをcodesに引き戻して評価しなおす
3. 上項をループし、codesが空になったら終わり。結果はvaluesから出てくる。