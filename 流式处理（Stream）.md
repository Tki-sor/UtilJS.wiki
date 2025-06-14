想要处理数据，但是不想写什么for，写起来觉得太麻烦？

来用Stream吧~
```js
// 将String转换为int
Stream.of("1", "2", "3").map(s => {
  Integer.parseInt(s)
})
```
也许你对java有所了解，认为Stream很吃性能不想使用他？没关系，这个使用的是StreamEx库，用起来和原本的Stream基本一致，但速度要快很多。