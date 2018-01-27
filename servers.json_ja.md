# ModPack 製作者へ
`config/serverobserver/servers.json` を作成することでサーバーリストや自動ログインをセットアップすることができます。

`servers` フィールドは配列で、サーバーリストに初期状態で追加することができます。あなたのサーバーを記入しましょう。

```json
{
	"servers": [
		{
			"serverName": "ExampleServer1",
			"serverIP": "example.com"
		},
		{
			"serverName": "ExampleServer2",
			"serverIP": "localhost"
		}
	],
	"autologin": {
		"serverName": "AutoLoginExampleServer",
		"serverIP": "127.0.0.1"
	}
}
```
※ `autologin`  フィールドはコンフィグファイルにどうされました。自動ログインしたいサーバーを記入しましょう。