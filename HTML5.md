### 推出的理由及目标
他的意图是想要把目前web上存在的各种问题一并解决掉了。
* web浏览器之间的兼容性很低
* 文档结构不过明确
* web应用程序的功能受到了限制

### 语法的改变
* 内容类型
* DOCTYPE声明 <!doctype html>
* 指定字符编码 <meta charset="UTF-8">
* 可以省略标记的元素
* 具有boolean值得属性
* 省略引号

### 新增的元素和废除的元素
新增的结构元素：
section
article
aside
header
hgroup
footer
nav
figure
### HTML5 Web Storage(存储)
HTML5 提供了两种在客户端存储数据的新方法：
* localStorage - 没有时间限制的数据存储
* sessionStorage - 针对一个 session 的数据存储（页面关闭即消失）

之前，这些都是由 cookie 完成的。但是 cookie 不适合大量数据的存储，因为它们由每个对服务器的请求来传递，这使得 cookie 速度很慢而且效率也不高。
在 HTML5 中，数据不是由每个服务器请求传递的，而是只有在请求时使用数据。它使在不影响网站性能的情况下存储大量数据成为可能。
对于不同的网站，数据存储于不同的区域，并且一个网站只能访问其自身的数据。
HTML5 使用 JavaScript 来存储和访问数据。


```
<body>
    <p id="msg"></p>
    <input type="text" id="input">
    <input type="button" value="保存数据" onclick="saveStorage()">
    <input type="button" value="读取数据" onclick="loadStorage()">
    <script>
    //sessionStorage
        function saveStorage(id){
            var target=document.getElementById(id);
            var str=target.value;
            //保存数据的方法 key value
            sessionStorage.setItem("message",str);
        }
        function loadStorage(id){
            var target=document.getElementById(id);
            var msg=sessionStorage.getItem("message");
            target.innerHTML=msg;
        }
    //localStorage
        function saveStorage(id){
            var target=document.getElementById(id);
            var str=target.value;
            localStorage.setItem("message",str);
        }
        function loadStorage(id){
            var target=document.getElementById(id);
            var msg=localStorage.getItem("message");
            target.innerHTML(msg)
        }
    </script>
</body>
```
