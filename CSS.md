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

# 省略
## 单行
```
    display: inline-block;
    width: 300px;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
```
## 多行
```
    display: -webkit-box;
    width: 300px;
    word-break: break-all;
    overflow: hidden;
    text-overflow: ellipsis;
    -webkit-line-clamp: 2;
    -webkit-box-orient: vertical;
  }
```
mask盖住
```
.ellipsis-node {
    position: relative;
    line-height: 20px;
    height: 40px;
    overflow: hidden;
    word-break: break-all;
  }
    .ellipsis-node::before {
      content: '...';
      position: absolute;
      z-index: 1;
      bottom: 0;
      right: 0;
      width: 1.5em;
      padding-left: 3px;
      box-sizing: border-box;
      background-color: white;
    }
    .ellipsis-node::after {
      content: '';
      display: inline-block;
      position: absolute;
      z-index: 2;
      width: 100%;
      height: 100%;
      background-color: white;
    } 
```