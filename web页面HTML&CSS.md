# 即问即整理
### 1、IOS APP 内嵌H5页面，当H5页面中使用了CSS3动画，会导致页面文本选择功能无法正常使用（拷贝、词典、添加……）。而直接将H5页面在浏览器中打开则是可以启用。
>
解决：如果页面需要使用文本选择功能，那么只能删除CSS3动画。

### 2、给HTML标签动态添加style，在ios是会导致添加的style无效
>
原因：直接使用HTML方式直接添加style，即document.documentElement.style="font-size: 30px"
>
解决：使用DOM 元素设置属性setAttribute来进行，即可生效！即：document.documentElement.setAttribute('style', 'font-size: 30px');

### 3、重定向（301-302）页面是否产生浏览器历史记录？如果是，浏览器表现是否存在差异？
>
测试：准备两个页面A，B；A页面作用是跳转到B，B页面通过location.href重定向到其他页面，使用浏览器返回302状态。
>
结果：通过测试使用location.href方式重定向一个页面，在IE8及以下会产生3个历史记录，一个为A，一个为B，一个为重定向页面。但在IE8+及主浏浏览器上却会会产生2条历史，一个为A，一个为重定向页面。效果与location.replace方法一样
>
解决：将location.href替换成location.replace方法，这样可以保证所有浏览器对于重定向的页面历史处理保持一致
