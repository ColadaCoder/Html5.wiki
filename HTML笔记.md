# HTML笔记
## 09-新增方法与历史管理
### 9.1 目录
* 新增选择器
* 获取class列表属性
* JSON的新方法
* 历史管理
### 9.2 新增选择器
1.document.querySelector()  选择单个元素

2.document.querySelectorAll()  选择一组元素

3.document.getElementsByClassName() 通过类名选择

### 9.3获取class列表属性
1. length :  class的长度

2. add()  :  添加class方法

3. remove()  :  删除class方法

4. toggle() :  切换class方法 

5.contains() : 判断类名是否存在返回bool值
 
### 9.4JSON的新方法
1. parse() : 把字符串转成json字符串中的属性要严格的加上引号
1. stringify() : 把json转化成字符串会自动的把双引号加上
1. 与eval的区别
	* eval()：对任何的字符串进行解析变成js
	* parse()：字符串中的属性要严格的加上引号
其他浏览器兼容
[下载json](http://www.json.org/)

### 9.5历史管理
1. onhashchange  ：
* 改变hash值来管理
1. history  ：
* 历史管理
* 服务器下运行
* pushState :  三个参数 ：数据  标题(都没实现)  地址(可选)
* onpopstate事件 :  读取数据   event.state
* back()  相当浏览器的后退按钮 
* go()  参数 0刷新  1下一页  -1上一页
* forward( )   相当浏览器的前进按钮 















