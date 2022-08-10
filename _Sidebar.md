# Location reload() 方法

Location.reload(forcedReload) 方法用来刷新当前页面。

forcedReload Boolean，默认为 false。

1、当取值为 true 时，将强制浏览器从服务器重新获取当前页面资源，而不是从浏览器的缓存中读取。以 GET 方式，从服务端取最新的页面, 相当于客户端点击 F5("刷新")

2、当取值为 false 或不传该参数时，浏览器则可能会从缓存中读取当前页面。