# popover 相对位移
当弹窗的内容移动时候，弹窗跟着移动。需要重新定位
```js

<el-popover
       :popper-options="{ boundariesElement: 'viewport', removeOnDestroy: true }"  //boundariesElement 默认的是body!
<el-popover


  setTimeout(() => {
     this.$refs[`popover${index}`][0].updatePopper() //用来重新计算位置的
  }, 500)

```

# table sortable排序混乱
sortable 对应的字段返回null， 改成'' 就正常

# table header slot
scope没有使用报错
```
<template slot-scope="scope"> ×
<template slot-scope="{}">  √
```

# input 输入数字 oninput异常
oninput 当输入中文的时候 v-model 失去绑定
```
<el-input v-model="ruleForm.XXX" oninput="value=value.replace(/[^\d]/g, '')" clearable></input>

// 解决
@blur="ruleForm.Id=$event.target.XXX"
```