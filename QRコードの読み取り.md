# 概要
jsQRというライブラリを使って読み取る。

# 方法
jsQRは、`const code = jsQR(imageData, width, height, options?);`でQRコードの画像を解析してくれる。

QRの画像をimageDataで与えてやる必要があるので、
1. QR画像をアップロードさせる
2. canvasにQR画像を描画する
3. canvasからgetImageDataしてQR画像のimageDataを取得
4. 取得したimageDataをjsQR()に入れて解析

これで一応できた。