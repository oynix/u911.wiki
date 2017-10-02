[Dribbble官方API说明](http://developer.dribbble.com/v1/)
> 官方网站说的比较详细和具体,我没有一一去试.下面依据我的理解,简单说明一下项目中会用到的几个API.其他API如若有需要请仔细研读上面链接内容.

按照内容类型区分, 一共分为6种
> 目录
>  1. [Buckets](#Buckets)
>  2. [Projects](#Projects)
>  3. [Shots](#Shots)
>  4. [Teams](#Teams)
>  5. [Users](#Users)
>  6. [Jobs](#Jobs)

<h2 id="Shots">Shots</h2>

### (一) shot

1. 获取所有的shot

 > 请求方式 : GET/shots

 **参数**

名称|类型|描述
---|---|---
list|string|**指定请求结果类型**<br>a. animated(带动画的shot) <br>b. attachments(有附属物的shot) <br>c. debuts(新品) <br>d. playoffs(老作品) <br>e. rebounds(回升品) <br>f. teams(团队合作的shot)<br>**默认值: 其中的任何一种**
timeframe|string|**限制结果的周期**<br>a. week(一周之内) <br>b. month(一月之内) <br>c. year(一年之内) <br>d. ever(任何)<br>**注意**:当`sort`的值为recent时, 该`timeframe`的值将会被忽略<br>**默认值: 从当前时间开始**
date|date|**限制`timeframe`为一个指定的日期,周,月,或者年.格式必须为YYYY-MM-DD**
sort|string|**该参数有以下几个可能值:**"<br>a. comments(评论)<br>b. recent(最近)<br>c. views(查看)<br>**默认时按照受欢迎度排序**

2. 获取某个具体的shot
> 请求方式 GET /shots/:id
3. 创建一个新的shot
> 暂时用不上, 有需再撰
4. 更新一个已存在的shot
> 暂时用不上, 有需再撰
5. 删除一个已存在的shot
> 暂时用不上, 有需再撰

### (二) 获取某个shot的attachments
> 请求方式 GET /shots/:id/attachments
### (三) 获取某个shot的buckets
> 请求方式 GET /shots/:id/buckets
### (四) 获取某个shot的comments
### (五) 获取某个shot的likes
### (六) 获取某个shot的projects
### (七) 获取某个shot的rebounds

<h2 id="Buckets">Buckets</h2>
暂无
<h2 id="Projects">Projects</h2>
暂无
<h2 id="Teams">Teams</h2>
暂无
<h2 id="Users">Users</h2>
暂无
<h2 id="Jobs">Jobs</h2>
暂无