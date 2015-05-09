###Kodiアドオン：iTunesプレイリストコンバータ マニュアル

iTunesプレイリストコンバータは、iTunesが管理しているライブラリ（iTunes Music Library）を、Kodiのプレイリストファイル（m3uファイル）に変換する機能、および、HTMLファイル（htmlファイル）に変換する機能を提供します。

初回起動時にはアドオン設定画面が表示されます。アドオン設定画面は「一般設定」および「HTML変換」の二つのカテゴリがあります。それぞれの設定を行った後、アドオン（ミュージック→アドオン→iTunes Playlist Converter）を選択すると、変換が始まり、ファイルが生成されます。

これらの設定は、アドオン設定からいつでも変更することができます。変更後、アドオンを選択すると、古いファイルは削除され、新しいファイルが生成されます。

アドオン設定画面では、以下にしたがって設定してください。

***

###一般設定

![アドオン設定画面（一般設定）](http://kodiful.com/misc/kodi-settings-m3u.png)

####iTunes Music Library.xmlへのパス

iTunes Music Library.xmlへのパス（Mac OS Xでは（"/Users/(username)/Music/iTunes/iTunes Music Library.xml"）を設定してください。アドオンは、ここで設定したxmlファイルを解析して変換処理を行います。

####ファイルパスを変換する

Kodiのプレイリストファイル（m3uファイル）に出力する音楽ファイルのパスの形式が、iTunes Music Library.xmlと異なる場合（ファイルパスの文字列を一部他の文字列と置換する必要がある場合）は、これをチェックしてください。

####変換前のパス

置換される文字列の部分（Mac OS Xでは"file:///"）をここに設定してください。

####変換後のパス

置換する文字列（Mac OS Xでは"/"）をここに設定してください。

***

###HTML変換

![アドオン設定画面（HTML変換）](http://kodiful.com/misc/kodi-settings-html.png)

####プレイリストをHTMLに変換する

HTMLファイルを生成する場合は、これをチェックしてください。

####HTMLプレイリストのディレクトリへのパス

生成されたHTMLファイルを書き込むルートディレクトリを設定してください。

***

###変換前と変換後

変換対象としたiTunesのプレイリスト画面です。

![iTunes画面](http://kodiful.com/misc/itunes.png?)

音楽ファイルが全部で25,000余りありますが、変換処理は数分で完了しました。

変換後はKodiのプレイリストとして、Kodi上でブラウズし、音楽再生することができます。

![Kodiプレイリスト画面](http://kodiful.com/misc/kodi-playlists.png)

また、生成したHTMLファイルはブラウザでブラウズできます。

![ブラウザ画面](http://kodiful.com/misc/safari.png)

出先からスマホでこのHTMLファイルをブラウズできるようしたので、購入済みのCDをうっかり二度買いすることがなくなりました。