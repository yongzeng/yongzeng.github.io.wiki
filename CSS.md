# flex 宽度压缩

当flex 宽度不够 ，子元素的width小于设置的值，例如witdh:100px, 其实只有80px

`flex-shrink: 0; //只有不为0的元素才会被压缩`

# 全局样式
`<style lang="less" scoped>`

不要轻易使用，污染全局，若要用给定特定的css名称。
若子组件使用，无论是否使用组件本地都被污染。千万不要写错成scope,完全改不动了。。。

# 整页的背景色
```
    background: #ECE9E9 -webkit-gradient(linear, 0% 0%, 0% 100%, from(#fff), to(#ECE9E9));
    background: #ECE9E9 -moz-linear-gradient(top, #fff, #ECE9E9);
```