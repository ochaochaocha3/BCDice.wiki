* `bcdiceCore.rb:1087:      dice_dat = roll(dice_cnt, dice_max, (@diceBot.sortType & 2), 0, signOfInequality, diff)`
    * バラバラロール
* `dice/AddDice.rb:298:    return @bcdice.roll(dice_wk, dice_max, sortType)`
    * 加算ロール
* `dice/RerollDice.rb:61:        @bcdice.roll(x, n, (@diceBot.sortType & 2), 0, signOfInequality, diff, rerollNumber)`
    * 個数振り足しロール
* `dice/UpperDice.rb:145:        @bcdice.roll(diceCount, diceMax, (@diceBot.sortType & 2), @upper, @signOfInequality, diceDiff)`
    * 上方無限ロール