VSCodeのMarkdown Previewにおいて, 表示をグローバルに調整する.

- 連続した bullet list 間の間隔を大きくする.

# 更新した場合の設定方法
```
3. push した commit のハッシュを使って, ~/formycode/dotfiles/vscode/settings.json に次の行を追加します. ハッシュを指定するのは, jsDelivr が古い版を返さないようにするためです.

"markdown.styles": ["https://cdn.jsdelivr.net/gh/masa0902dev/vscode-md-preview-style@<commitのハッシュ>/md-preview.css"],
4. jsDelivr が CSS を text/css で返すことを curl で確かめます. 表示はユーザに見てもらいます.

CSS を直すときは, 直して push し, settings.json のハッシュを新しいものに書き換えます.
```
