不是基本数据类型，是java基本数据类。

现在你可以通过Integer、Boolean（但没有String）来直接访问java的这些基本数据类，当然，因为一些原因，无法通过ProbeJS来补全（也许可能会写个包装类？）。

当然，如果不知道有什么方法，也可以用`IntegerW.of(String s)`之类的，在kubejs则是可以：
```js
IntegerW.of(1)
IntegerW.of("1")
```
因为在kubejs中，类型是不那么明确的，1实际是"1.00"，这个包装器通过一些调整来防止接收到这样的字符串导致报错。