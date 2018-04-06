【調査中】

上部ツールバーの「Run All(またはActive) Contract」を選択して実行しようとすると、下記のエラーが出てコントラクト実行されない。
> Starting sandbox
> Could not start sandbox: Sandbox is not available

→Sandboxへの接続が不良？<br>　　
→Chromeのデベロッパーツールにて、下記のログが出ることを確認
> OPTIONS http://ethstudio.japaneast.cloudapp.azure.com:8555/sandbox/ net::ERR_CONNECTION_REFUSED
