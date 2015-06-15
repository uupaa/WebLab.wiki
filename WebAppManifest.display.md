
このエントリでは WebAppManifest の display プロパティについて説明しています。

## display

`display` プロパティで表示方法を指定できます。


```json
{
    "display": "fullscreen"
}

{
    "display": "standalone"
}

{
    "display": "minimal-ui"
}

{
    "display": "browser"
}
```


- fullscreen
    - フルスクリーン表示になります
- standalone
    - ネイティブアプリとよく似た状態になります
    - ナビゲーションバーは非表示になりますがステータスバーなどは表示されるかもしれません
- minimal-ui
    - 簡素なUI付きでページを表示します
- browser
    - ブラウザと同様の表示を行います



CSS MediaQuery で display モードを判別するには以下のようにします。

```css
@media all and (display-mode: fullscreen) {
    ...
}
@media all and (display-mode: standalone) {
    ...
}
@media all and (display-mode: minimal-ui) {
    ...
}
@media all and (display-mode: browser) {
    ...
}
```

JavaScript で display モードを判別するには以下のようにします。

```js
const fullscreenMode = global.matchMedia( "(display-mode: fullscreen)" );

fullscreenMode.onchange = (e) => { ... }

if (fullscreenMode.matches) { ...  }
```



