現在はbcdice.rbからCLIで動作するBCDiceを起動することができない。原因は、[bcdice.rbの最後にある引数解析](https://github.com/torgtaitai/BCDice/blob/92bba5e8975848e591c20955f5c1dea6d8020163/src/bcdice.rb#L56-L62)によって以下のように分岐するため。

* 引数が0個または、最初の引数が `"createExe"` だった場合：GUIで起動する。
* 引数が1個の場合：ゲームタイプを「DiceBot」にし、引数を入力として結果を出力する。
* 引数が2個以上の場合：最初の引数をゲームタイプにし、2つめの引数を入力として結果を出力する。

# GUIの場合の引数の処理

GUIの場合、bcdiceGui.rbを読み込んで `mainBcDiceGui` 関数を実行する。引数の処理はBcDiceDialog#initializeで行われる。呼び出されるBcDiceDialog#analizeArgsはArgsAnalizerの新しいインスタンスを作り、ArgsAnalizer#analizeを実行して引数の処理を行う。