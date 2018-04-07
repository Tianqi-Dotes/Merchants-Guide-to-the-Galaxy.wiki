Welcome to the Merchants-Guide-to-the-Galaxy wiki!
这里当作博客记录一些学习的笔记
## # ## -------------------------------------------------------------------------------
## # ## 解决了数据库日期存储datetime造成差异的问题。
在java new Date()之后精确到了毫秒，存储datetime会造成误差。所以解决方式是.getTime()方法获得Long型或者timestamp时间戳。
实践中使用Long型解决了问题。