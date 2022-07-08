# transform变形
## transform-origin 原点
`transform-origin: x-axis y-axis z-axis;`
默认 50% 50% 0

## rotate旋转 【轴翻转】
`rotate(deg) `
`rotate3d(x,y,z,angle)`
`rotateX(deg)`
`rotateY(deg)`
`rotateZ(deg)`

2D 旋转正值顺时针，负值逆时针
`transform:rotate(7deg)`

## translate位置
`translate(x,y)`
`translate3d(x,y,z)`
`translateX(x)`
`translateY(y)`
`translateZ(z)`

```css
/* X轴,Y轴各偏移150px */
transform: translate(150px, 150px);
```

## scale缩放
`scale(x[,y]?)`
`scale3d(x,y,z)`
`scaleX(x)`
`scaleZ(z)`

0<n<1: 缩小. n>1 放大 当为负值的时候.表示反向放大或缩小.

## skew倾斜程度【原点翻转】
`skew(x-angle,y-angle)`
`skewX(angle)`
`skewY(angle)`

角度正值时,向逆时针倾斜; 角度为负值时, 向顺时针倾斜. 元素的几何中心点不移动不变化.

## perspective 【3D透视】
`perspective(n)`

number 值越小.透视效果越明显
①:要放在 transform其他属性的前面.否则不会产生效果.
② 一般加上-webkit-transform ,兼容性更好.

```css
/* perspective要放在 rotate的前面才会产生效果 */

  transform: perspective(300px) rotateY(40deg);

  -webkit-transform: perspective(300px) rotateY(40deg);
```

## matrix控制锚点
`matrix(n,n,n,n,n,n)`
`matrix3d(n,n,n,n,n,n,n,n,n,n,n,n,n,n,n,n)`

***

# transtion过渡

***

# animation动画
