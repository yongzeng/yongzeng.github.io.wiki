# 伪类 pseudo-class ：处于特殊状态的元素
为了弥补选择器不足，只有符合触发条件。可以使用多个伪类。
`:hover,:visit,:link`

# 伪元素 pseudo-element ：：元素中特别的内容
有内容的元素，但是不在DOM树。使用一个伪元素。伪对象要配合content属性一起使用
`::before ::after ::first-letter ::first-line`
`::selection ::placeholder ::backdrop`

伪元素产生新对象，在DOM树中看不到，但是可以操作；伪类不产生新的对象，仅是DOM中一个元素的不同状态


before/:after是Css2的写法，::before/::after是Css3的写法
所以css2的要比css3的兼容好  :before/:after 的兼容性要比::before/::after好
不过在H5开发中建议使用::before/::after比较好 