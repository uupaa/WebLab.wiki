このエントリでは WebAppManifest について説明します。

WebAppManifest は、Web と App のギャップを埋めるための設定ファイル(manifest.json) についての仕様です。

WebAppManifest を使うと以下の機能が利用可能になります。

- Webページをホームスクリーンにアイコン化することができます(従来よりも簡単になります)
- アドレスバーやステータスバーといったUI要素を隠した状態で起動する事ができます
- 縦持ち/横持ちモードを指定可能になります。ゲーム中に画面の回転を禁止する事が可能になります

これらを組み合わせて使う事で、ネイティブアプリとのギャップの幾つかを埋める事が可能になり、ゲームはよりゲームらしく、没入感の高い画面構成にすることができます。

## load WebAppManifest

WebAppManifest を使用するためには、HTML に一行追加する必要があります。

```html
<!DOCTYPE html><html><head>
<meta name="viewport" content="width=device-width, user-scalable=no">
<meta charset="utf-8">
<title>...</title>
<link rel="manifest" href="manifest.json">  <!-- この行を追加します -->
</head>
<body>
...
</body>
</html>
```

## typical manifest.json

標準的な manifest.json は以下のように記述します。  
プロパティには必須のものと、省略可能なものがあります。

```json
{
    "name":         "a long long long name",
    "short_name":   "a short name",
    "icons": [{
        "src":      "icon.png",
        "sizes":    "48x48",
        "type":     "image/png"
    }, {
        "src":      "icon-2x.png",
        "sizes":    "96x96",
        "type":     "image/png"
    }],
    "start_url":    "index.html",
    "display":      "standalone",
    "orientation":  "langscape"
}
```

| Property                          |                        |
|-----------------------------------|------------------------|
| [display](WebAppManifest.display) | 表示方法を指定します     |