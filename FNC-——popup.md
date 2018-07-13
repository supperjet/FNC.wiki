## 1.老版popup
* 路径：src/components/popup.vue
### 入口参数说明
```js
    mask: {           //是否显示遮罩层
      type: Boolean,
      default: true
    },
    position: {      //默认为底部，传入 ‘center’ 显示在中间
      type: String,
      default: ""
    },
    content: {       //弹出内容， 支持参数字符串方式和slot方式传入 
      type: String,
      default: ''
```
### 对外暴露事件
```js
EVENTS = { MASK_CLICK: "mask-click" };
```
## 2.新版ncfPop
* 路径：src/components/ncfPop
### 常用参数说明
```js
   hasMask: {        //是否显示遮罩层
      type: Boolean,
      default: true,
    },
    maskClosable: {  //点击遮罩是否可以关闭
      type: Boolean,
      default: true,
    },
    position: {      //内容位置， 支持：center， bottom， top, left, right 五种方向
      type: String,
      default: 'center',
    },
    preventScroll: {   //是否阻止外层滚动
      type: Boolean,
      default: false,
    },
    preventScrollExclude: {    //非阻止滚动元素，如字符串形式的class名（'.squre'）
      type: [String, HTMLElement],
      default() {
        return ''
      },
    },
```
### 对外暴露事件
```js
EVENTS = {
  BEFORE_HIDE: 'before-hide',
  BEFORE_SHOW: 'before-show',
  SHOW: 'show',
  HIDE: 'hide'
}
```
### 对外方法
```js
show, hide
```