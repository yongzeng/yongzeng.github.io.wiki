# 缓存  
为了节约带宽，减少请求，前端部分资源如js，css,图片，等进行缓存。但是版本发布后，找不到资源或者没有更新的问题。
vue版本方案， 每次路由切换生成一个新的时间戳，内容是上线版本key。若key不对，全部重新加载

### 缓存策略
* 强制缓存 一次握手 读取缓存  200  Expires Cache-control Pragma
* 协议缓存 二次握手 判断是否更新 304 Last-Modify/If-Modify-Since ETag/If-None-Match

### 更新操作
* 浏览器直接回车 读缓存
* 普通刷新 (F5)：实际是浏览器将 cache-control 的 max-age 直接设置成了 0，让缓存立即过期，直接走协商缓存路线
* 强制刷新 (Ctrl + F5)：浏览器不使用缓存，因此发送的请求头部均带有 Cache-control: no-cache(为了兼容，还带了 Pragma: no-cache)。服务器直接返回 200 和最新内容。
 
### 缓存存放位置
* Service Worker 优先级高 fetch
* memory cache 内存 快 关闭窗口没有  例如 <link rel="preload">。这些显式指定的预加载资源
* disk cache 硬盘 多 保存久

### Location.reload
`Location.reload(forcedReload) `
方法用来刷新当前页面。

forcedReload 该参数要求为布尔类型，默认为 false。

1、当取值为 true 时，将强制浏览器从服务器重新获取当前页面资源，而不是从浏览器的缓存中读取。以 GET 方式，从服务端取最新的页面, 相当于客户端点击 F5("刷新")

2、当取值为 false 或不传该参数时，浏览器则可能会从缓存中读取当前页面。

***

# chrome waterfall

瀑中有好几种颜色：浅灰，深灰，橙色，绿色，蓝色结合上面的解释，颜色代表的含义了：

浅灰：查询中
深灰：停滞，代理转发，请求发送
橙色：初始连接
绿色：等待中
蓝色：内容下载

纵向的紫色的线
紫线之前，都是通过HTML文件进行加载的资源，要么是链接的SRC，要么是脚本的SRC;而紫线之后，就成了通过执行HTML文件加载进来的js script，进行加载资源的操作。

# formData传递数组

1. 数组，post请求拼接城字符串
2. 数组字符串 JSON.stringfy()
3. `formData.append('key',aaaaaaa) //多次appned 循环 √  数组`
4. ```formData.append(\`list[${index}].name\`,aaaaaaa)``` 循环 没有尝试 数组对象

# DOM 编辑
1. dom 属性`contenteditable="true"`
2. 样式 `-webkit-user-modify: read-write; `

# preload 和 prefetch 的区别

preload 是告诉浏览器页面必定需要的资源，浏览器一定会加载这些资源。

prefetch 是告诉浏览器页面可能需要的资源，浏览器不一定会加载这些资源。