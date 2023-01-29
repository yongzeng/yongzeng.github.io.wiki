# 异步迭代器 for await...of
循环中需要异步
```js
 for await (variable of itrable){
  statement
 }
```

```js

循环体{

 console.log(111)

 promise(){resolve(ii)}//循环

}

console.log(33)
```
***

× forEach await 回跳出循环  11 33 ii

√ for await of  会按照循环 得到最后结果    循环等待每个Promise对象变为resolved状态才进入下一步  11 ii  11 ii 33

× for of 同步进行循环，   11 11 11(几乎同时返回) 33 ii ii ii // 1560092345730 2000// 1560092345730 1000// 1560092346336 3000

# 下载
* url 直接下载静态文件
* blob  --| 有请求 流文件
* base64--| 有请求 一种编码

# 定时器setTimeout 和 setInterval

* setTimeout  间隔时间 + 函数执行时间fnT

* setInterval 间隔时间

fnT>间隔时间 ，浏览器不会同时创建两个相同的间隔计时器.不依次执行。

# 字符串数字比较大小

比较大小是从第一位开始，若相等则依次继续。

`'88'>'10000' //true`

# return 和 return false 的区别
1. return返回null，起到中断方法执行的效果，只要不return false事件处理函数将会继续执行，表单将提交。
2. return false，事件处理函数会取消事件，不再继续向下执行。比如表单将终止提交。
```js
<form action="index.jsp" method="post" onsubmit="return submitTest();"> <INPUT value="www">
 <input type="submit" value="submit">
</form>

<script>
    function submitTest() {
       return;
    } 
</script>
上面这段代码将继续提交表单
```

# 原型链
Object.prototype 的原型之母，任何原型都源自它

Function.prototype 是构造函数之母，任何构造函数都由它创建，包括它自己

![原型链](https://segmentfault.com/img/remote/1460000008766300)

# 表单禁用，按钮可以点击
方法： 表单嵌入表单 不受影响
