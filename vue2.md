# vue2-ace-editor
## groovy 报错 Uncaught SyntaxError: Unexpected token '<'
解决方案 require('brace/snippets/groovy')


# 父子组件通信

父子组件通信，都是单项的，很多时候需要双向通信。方法如下：

　　1、父组件使用：msg.sync="aa"  子组件使用$emit('update:msg', 'msg改变后的值xxx') 

　　2、父组件传值直接传对象，子组件收到对象后可随意改变对象的属性，但不能改变对象本身。

　　3、父组件使用： v-model 。  v-model实现双向绑定的语法糖
   `<input type="text" :value="username" @input="username = $event.target.value" />`

# 验证切换

表单验证  一会必填一会不必填

`:rules="[{ required: <条件>, message: '此项必填', trigger: 'change' }]"`