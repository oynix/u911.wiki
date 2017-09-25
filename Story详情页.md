
### 1. ToolBar的Navigation和Title的间距不正常
**问题描述:** 当设置了NavigationIcon之后, Title和Navigation的间距变大了一些.

**问题解决:** 在布局文件中设置`ToolBar`的`contentInsetStart`和`contentInsetStartWithNavigation`以及`titleMarginStart`属性值为`0dp`即可.

**问题原因:** [这里有具体描述](http://www.jianshu.com/p/27563ef79c0e)

### 2. ToolBar Title字体颜色问题
**问题描述:** 直接在xml文件中设置`app:titleTextColor="@android:color/white"`或是`android:textColor"@android:color/white"`无效果

**问题解决:** [在这里找到了解决办法](http://blog.csdn.net/qq275436459/article/details/47132133)

### 3. WebView加载网页内容
设置`WebView.getSettings().setDomStorageEnabled(true)`, 将请求得到的网页body, css, js等组合到一起,隐藏header, 再通过`WebView.loadData(String, String, String)`显示出来, 避免各种格式问题以及网页大小和手机屏幕不匹配的问题.