# 現状

現在はbcdice.rbからCLIで動作するBCDiceを起動することができない。原因は、[bcdice.rbの最後にある引数解析](https://github.com/torgtaitai/BCDice/blob/92bba5e8975848e591c20955f5c1dea6d8020163/src/bcdice.rb#L56-L62)によって以下のように分岐するため。

* 引数が0個または、最初の引数が `"createExe"` だった場合：GUIで起動する。
* 引数が1個の場合：ゲームタイプを「DiceBot」にし、引数を入力として結果を出力する。
* 引数が2個以上の場合：最初の引数をゲームタイプにし、2つめの引数を入力として結果を出力する。

## GUIの場合の引数の処理

GUIの場合、bcdiceGui.rbを読み込んで `mainBcDiceGui` 関数を実行する。引数の処理はBcDiceDialog#initializeで行われる。呼び出されるBcDiceDialog#analizeArgsはArgsAnalizerの新しいインスタンスを作り、ArgsAnalizer#analizeを実行して引数の処理を行う。

## 引数 `"createExe"` は必要ない

コンパイル時かどうかの判断を引数 `"createExe"` で行っていて処理が複雑になっているが、クラスOcraが定義されているかどうかを調べればより簡単に判定できる。

> You can detect whether OCRA is currently building your script by looking for the 'Ocra' constant. If it is
> defined, OCRA is currenly building the executable from your script. For example, you can use this to avoid
> opening a GUI window when compiling executables:
>
> ```ruby
> app = MyApp.new
> if not defined?(Ocra)
>   app.main_loop
> end
> ```
>
> https://github.com/larsch/ocra#detecting-ocra

# 分離の方針

* 引数の個数による分岐は廃止する。
* bcdice.rbはCLI版を起動するようにする。
* GUI版はbcdiceGuiWindows.rbから起動できるようにする。
* 引数の解析は標準ライブラリのoptparseを使うようにし、CLIとGUIで共通にする。