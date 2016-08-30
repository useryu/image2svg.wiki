Welcome to the image2svg wiki!
通过获取图片的色块，再生成SVG。所以程序的关键是找出指定的色块。
如果需要调整，请实现自己的 IColorComparer， 并替换默认的 HSBColorComparer， 另外一个色块识别的实现是 GrayLevelColorComparer。