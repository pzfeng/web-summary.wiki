#即问即整理
1、IOS APP 内嵌H5页面，当H5页面中使用了CSS3动画，会导致页面文本选择功能无法正常使用（拷贝、词典、添加……）。而直接将H5页面在浏览器中打开则是可以启用。
解决：如果页面需要使用文本选择功能，那么只能删除CSS3动画。

2、给HTML标签动态添加style，在ios是会导致添加的style无效
原因：失效原因应该是直接使用HTML方式直接添加style，如document.documentElement.style="font-size: 30px"
解决：使用DOM 元素设置属性setAttribute来进行，即可生效！即：document.documentElement.setAttribute('style', 'font-size: 30px');
