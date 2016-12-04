インタープリタのリリース情報を提供します。

#最新情報
[2016/12/04] BeGIC ver0.0.1をリリースしました。<br>
[2016/11/28] 12月初旬にBeGICver0.0.1 リリース予定です。なお、インタープリタの更新項目の予定一覧を追加しました。<br>
[2016/11/13] BeGIC ver0.0.0をリリースしました。<br>
[2016/11/01] BeGICインタープリタのプロトタイプver0を11月13日にリリースします。

#Interpreter

##更新予定項目
* Enpty型(空値)を表すデータ型の追加。
* 固定値代入文の追加。(『:=』による代入は固定値とする。)
* 標準入力gets関数の追加(Inputコマンドからの仕様変更)。
* コレクション操作関数の追加。
* スレッド操作コマンドsleepの追加。
* REPL(Read Eval Print Loop)機能の追加。
* BeGIC標準ブロックおよび定数『BeGIC fixtures』追加。実行前にfixturesフォルダ配下のBeGICソースを読み込みを行う。
* インタープリタと描写処理を分けマルチスレッド化。(Queueを用いて順番に描写を行う。)

##最新の更新内容
* sin,cos,tanなど各種数学関数の追加。
* コマンドpoint,line,haveの追加。
* color型の追加。
* コレクション代入（hash["a"]などに代入するとき）のバグ修正。

##最新のビルド
* BeGIC version 0.0.1 (2016/12/04) <br>
[begic-0_0_1.zip](https://github.com/Ikepeeee/BeGIC/raw/master/build/begic/interpreter/prototype/0_0_1/begic-0_0_1.zip) (Windows 32bit/64bit)


##過去のビルド
* BeGIC version 0.0.0 (2016/11/13) <br>
[begic-0_0_0.zip](https://github.com/Ikepeeee/BeGIC/raw/master/build/begic/interpreter/prototype/0_0_0/begic-0_0_0.zip) (Windows 32bit/64bit)
    + 各種構文(for, loop, while, if)の実装。
    + 数値、文字列、真偽値、リスト、ハッシュの実装。
    + 各種コマンド(puts, print, line, window)の実装。

#API

##最新の更新内容

##最新のビルド

##過去のビルド