> 注：基于老版popup

* 路径： src/components/baseActionSheet.vue

### 对外参数
```
    isNeedHeader: {    //是否需要头部
        type: Boolean,
        default: true
    },
    isNeedFooter: {   //是否需要底部
        type: Boolean,
        default: true
    },
    isNeedHeaderCancel: { //是否需要关闭按钮
        type: Boolean,
        default
```
slot 插槽支持title、content、footer

### 对外方法
```js
hide, show
```
### 示例
* 路径： src/examples/baseActionSheet-show.vue

注： 可基于此构建大部分弹出层显示