|  調べた項目 | 説明 |
| :----- | :----- |
| JavaScriptとJQueryの違い | JavaScriptはWEBページの制御機能を実現するスクリプト言語である。それに対して、jQueryはJavaScriptを用いて書かれたプログラムの集合体(ライブラリ)である。 |
| id属性とclass属性の違い | id属性はHTML内で値が重複してはならない。<br>class属性はHTML内で同じ値を何度も用いることが可能。 |
| getElementsByClassName | 引数に指定されたクラス名を持つ要素を取得する。<br> 書き方）document.document.getElementsByClassName("クラス名");|
| getElementById | 引数に指定されたIDを持つ要素を取得する。<br> 書き方）document.document.getElementById("ID"); |
| getElementsByClassNameとgetElementByIdの返り値の違い | id属性は1つのHTMLの中で重複しないので、該当する一つの要素を返り値とする。それに対して、class属性は一つのHTMLの中で複数存在する場合があるので、該当するすべての要素をHTMLCollectionという配列で返す。 |
| HTMLCollection | HTML要素の集合体である。構造は配列に似ており、インデックス番号を指定することでアクセスが可能。 |
| createElementとは？ | 要素の新規作成を行う。作成した要素はappendChildなどを用いて要素に追加を行う。<br>書き方）element=document.createElement(要素名) |
| appendChildとは？  | 引数に追加する要素を指定することで、親要素に対して指定した要素を子要素として追加することができる。<br>書き方）対象の親要素.appendChild(追加する要素) |
| removeChildとは？　| 引数に削除する子要素を指定することで、親要素から指定した子要素を削除することができる。<br>書き方）対象の親要素.appendChild(削除する要素)  |
| cloneNodeとは？ | 指定した要素の複製を行う。引数をtrueにすると子要素も複製され、falseだと指定された要素だけの複製となる。<br>書き方）複製対象の要素.cloneNode(trueもしくはfalse) |
| classListとは？ | 対象要素に設定しているクラスを配列のように扱うことができる。<br>classListに対しては以下の操作を行うことができる。<br>add：クラスを追加する。<BR>remove：クラスを削除する。<BR>contains：クラスが含まれているか確認する。(真偽値で返す)<BR>toggle：クラスが含まれていれば削除、含まれていなければ追加する。 |
| addEventListenerとは？ | 指定した要素に対して、特定のイベントが発生した場合、関数処理を実行するよう決めておくことができる。<br>書き方)<br>対象要素.addEventListener(イベント, 関数, 真偽値(基本的にfalse)); |
| ボタン有効化 | 対象のボタンに対して、「disabled」もしくは「空白」を指定することで有効無効を変更できる。<br>書き方）<br>対象ボタン.disabled="disabled"; //無効にする<br>対象ボタン.disabled=""; //有効にする |
| let、var、constの違い | var:再宣言、再代入が可能である。<br>let:再宣言が不可、再代入が可能である。<br>const:再宣言、再代入が可能である。 |
| スコープの範囲<br>(グローバル、関数、ブロック) |  |
| グローバル変数とローカル変数 | グローバル変数：プログラムのどこからでもアクセスできる変数 |
| グローバル汚染 | 複数ファイルで作成するプログラムの場合、あるファイルでグローバル変数を宣言し、他のファイルでも同じ名前の変数を宣言した場合、同じ名前の変数が複数存在することになってしまう。そのため、名前が衝突してしまい、予期しない動作が行わてしまう。 |
| グローバル汚染の解決法 |  |
| 即時関数 | 定義すると同時に実行する関数である。<br>主な利用目的はブロック内からのホイスト回避や、グローバルスコープ名の汚染回避などが可能となる。 |
| use strict |  |
