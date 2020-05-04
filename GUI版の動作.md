# GUI版の動作

## bcdice.rb

GUI版のエントリポイント。引数が0個または `"createExe"` だった場合、bcdiceGui.rbの `mainBcDiceGui` 関数を実行してGUIを用意する。

## bcdiceGui.rb

### `mainBcDiceGui` 関数

```ruby
def mainBcDiceGui
  BCDiceGuiApp.new.main_loop
end
```

### `BCDiceGuiApp` クラス

```ruby
class BCDiceGuiApp < Wx::App
  private

  def on_init
    BCDiceDialog.new.show_modal
    return false
  end
end
```

### `BCDiceDialog` クラス

#### コンストラクタ

GUI要素の準備は省略。

1. 設定一覧の準備
2. 設定の読み込み
3. 起動時に接続するようになっていなければ、IRCボットを準備する（ircBot.rbの `getInitializedIrcBot()`）

#### `getInitializedIrcBot` 関数（ircBot.rb）

1. IRCクライアントを作る。
2. JOINするチャンネルを設定する。
3. ゲームシステムを設定する。
4. 拡張表を読み込む。

```ruby
def getInitializedIrcBot()
  ircBot = IrcClient.new(
    $server,
    $port,
    {
      :nick => $nick,
      :user => $userName,
      :real => $ircName
    }
  )

  room = $defaultLoginChannelsText.split(',').first
  ircBot.setRoom(room)

  ircBot.setGameByTitle($defaultGameType)

  unless $extraCardFileName.empty?
    ircBot.readExtraCard($extraCardFileName)
  end

  return ircBot
end
```

#### 接続処理

##### 「接続」ボタン押下時の処理

```ruby
def on_execute
  setConfig
  startIrcBot
  @executeButton.enable(false)
  @stopButton.enable(true)
rescue StandardError => e
  Wx.message_box(e.to_s)
end
```

##### `setConfig` メソッド

グローバル変数への代入。できるだけなくしたい。

```ruby
def setConfig
  $server = @serverName.get_value
  $port = @portNo.get_value.to_i
  $defaultLoginChannelsText = @channel.get_value
  $nick = @nickName.get_value
  $defaultGameType = @gameType.get_string_selection
  $ircCode = getSelectedCharacterCode
  $extraCardFileName = @extraCardFileText.get_value
end
```

##### `startIrcBot` メソッド

IRCボットには、終了時用コールバックと出力用コールバックを設定している。

終了時用コールバックが設定されていると、終了用コマンドを受信したとき、IRCボットの `quit` メソッドを呼び、設定されたコールバックを呼ぶ。

出力用コールバックは、IRCボットの `printText` メソッドで使われる。

```ruby
def startIrcBot
  @ircBot = getInitializedIrcBot()

  @ircBot.setQuitFuction(proc { destroy })
  @ircBot.setPrintFuction(proc { |message| printText(message) })

  startIrcBotOnThread
  startThreadTimer
end
```

#### コマンドテスト機能

```ruby
def onEnterTestInputCatched
  debug("onEnterTestInput")

  bcdiceMarker = BCDiceMaker.new
  bcdice = bcdiceMarker.newBcDice()
  bcdice.setIrcClient(self)
  bcdice.setGameByTitle(@gameType.get_string_selection)

  arg = @testInput.get_value
  channel = ""
  nick_e = ""
  tnick = ""
  bcdice.setMessage(arg)
  bcdice.setChannel(channel)
  bcdice.recievePublicMessage(nick_e)
end
```

## BCDice本体がIRCボットに要求するインターフェース

`BCDice#setIrcClient` でボットをBCDice本体（bcdiceCore.rbの `BCDice` クラス）に渡す。BCDice本体では、`@ircClient` を通してボットに指示が伝えられる。

`@ircClient` が使われるBCDice本体のメソッドは以下のとおり（意外と少ない）。

* `BCDice#quit()`：終了コマンド（`$quitCommand`）を受信したときに呼ばれる。
* `BCDice#sendMessage(to, message)`：メッセージを送信するメソッド。主にBCDiceとCardTraderが呼び出す。
    * `to`：送信先のチャンネル。
    * `message`：送信するメッセージ。
* `BCDice#sendMessageToOnlySender(message)`：送信者のみにメッセージを返信するメソッド。インスタンス変数 `@nick_e` を使用する。
    * なお、cgiDiceBot.rbでは `nick_e` は必ず空文字列としている。したがって、ロール結果の文字列は `: 内容` の形になる。これの先頭に `"\n#{gameType} "` が付加されて、最終的な出力が生成される。
* `BCDice#sendMessageToChannels(message)`：全チャンネルにメッセージを送信するメソッド。