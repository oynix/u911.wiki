> [官网介绍](http://gank.io/api)


## **1. 每日数据： http://gank.io/api/day/年/月/日**

参数说明 
* 年4位数字,例如2017; 月2位数字, 例如09; 日2位数字, 例如27.
* 非法日期报500错误.

返回数据

![JSON对象内容](http://owx4u32tu.bkt.clouddn.com/image/blog/%E5%BE%AE%E4%BF%A1%E6%88%AA%E5%9B%BE_20170927112331.png)
* JSON对象
  * category

    数组(可能为空), 代表今天哪些板块有内容.
  * error

    true | false, 是否请求错误
  * results

    **对象**(不是数组), 与category一一对应

![数据体内容](http://owx4u32tu.bkt.clouddn.com/image/blog/%E5%BE%AE%E4%BF%A1%E6%88%AA%E5%9B%BE_20170927113830.png)

* Android (数组, Android类型的新闻)
  * _id
  * createAt
  * desc
  * publishedAt
  * type
  * url
  * used
  * who

** 其他类型(ios, 前端等)与之同理. **

***
