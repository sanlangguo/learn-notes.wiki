### 常见的传值方式
* props
* $emit
* mixins
* EventBus
* Vuex

#### props 
> vue官方解释：可以是数组或对象，用于接收来自父组件的数据。props 可以是简单的数组，或者使用对象作为替代，对象允许配置高级选项，如类型检测、自定义验证和设置默认值。

* 根据项目需求可以加入类型检测

```
    Vue.component('my-component', {
      props: {
      // 基础的类型检查 (`null` 和 `undefined` 会通过任何类型验证)
      propA: Number,
      // 多个可能的类型
      propB: [String, Number],
      // 必填的字符串
      propC: {
       type: String,
       required: true
      },
      // 带有默认值的数字
      propD: {
       type: Number,
       default: 100
      },
      // 带有默认值的对象
      propE: {
       type: Object,
       // 对象或数组默认值必须从一个工厂函数获取
        default: function () {
         return { message: 'hello' }
        }
      },
      // 自定义验证函数
      propF: {
        validator: function (value) {
          // 这个值必须匹配下列字符串中的一个
          return ['success', 'warning', 'danger'].indexOf(value) !== -1
         }
        }
       }
     })
```
[vue props 点击查看dom](https://codepen.io/sanlangguo/pen/VweepJN?editors=1111)


#### $emit
> vue官方解释：触发当前实例上的事件。附加参数都会传给监听器回调。其实就是 $emit 触发父组件的方法并且可以传值给父组件，参数[...args]

[vue $emit 点击查看dom](https://codepen.io/sanlangguo/pen/XWXXRMP)

#### mixins
> vue官方解释：选项接收一个混入对象的数组。这些混入对象可以像正常的实例对象一样包含实例选项，这些选项将会被合并到最终的选项中，使用的是和 Vue.extend() 一样的选项合并逻辑。也就是说，如果你的混入包含一个 created 钩子，而创建组件本身也有一个，那么两个函数都会被调用。Mixin 钩子按照传入顺序依次调用，并在调用组件自身的钩子之前被调用。

> 我们可以在mixins 设置data 引入的组件都可以访问 mixins 里面的数据，也可以设置func, 以此达到共享生命周期所处理的事情，data和fuc

[vue mixins 点击查看dom](https://codepen.io/sanlangguo/pen/BajjREw)


