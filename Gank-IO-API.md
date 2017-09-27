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

**其他类型(ios, 前端等)与之同理.**

***

## **2. 随机数据：http://gank.io/api/random/data/分类/个数**

参数说明

* 数据类型：福利 | Android | iOS | 休息视频 | 拓展资源 | 前端
* 个数： 数字，大于0

***

## **3. 某一类别的所有干货: http://gank.io/api/data/category/count_per_page/page**

参数说明
 * category 类别 福利 | Android | iOS | 休息视频 | 拓展资源 | 前端
 * count_per_page  每页数据的数量
 * page 取第几页
例如, http://gank.io/api/data/Android/10/1 表示每10条数据分一页, 取第1页的数据

***

## **4. 获取发过干货的日期 http://gank.io/api/day/history**

***

## **5. 搜索API http://gank.io/api/search/query/listview/category/Android/count/10/page/1**

 * category 后面可接受参数 all | Android | iOS | 休息视频 | 福利 | 拓展资源 | 前端 | 瞎推荐 | App
 * count 最大50

## **6. 获取某几日网站数据 http://gank.io/api/history/content/2/1**
 *  2 代表每页2 个数据，1 代表：取第一页数据

***

## **7. 获取某一日网站数据 http://gank.io/api/history/content/day/2016/05/11**

***
## **8. 分类获取数据 http://gank.io/api/data/数据类型/请求个数/第几页**

 * 数据类型： 福利 | Android | iOS | 休息视频 | 拓展资源 | 前端 | all
 * 请求个数： 数字，大于0
 * 第几页：数字，大于0
