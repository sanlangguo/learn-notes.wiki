* constructor()

  如果不初始化 state 或不进行方法绑定，则不需要为 React 组件实现构造函数。

  通常，在 React 中，构造函数仅用于以下两种情况：

  1.  通过给 this.state 赋值对象来初始化内部 state。

  1. 为事件处理函数绑定实例
```
constructor(props) {
  super(props);
  // 不要在这里调用 this.setState()
  this.state = { counter: 0，color: props.color };
  this.handleClick = this.handleClick.bind(this);
}

如此做毫无必要（你可以直接使用 this.props.color），同时还产生了 bug（更新 prop 中的 color 时，并不会影响 state）。
```
* componentWillUpdate()

  当组件再次渲染时，在 render() 方法前调用（props或state发生改变时会触发该方法）
* componentDidUpdate()

  在 render() 函数执行完毕，且更新的组件已被同步到 DOM 后立即调用。该方法不会在初始化渲染时触发
* componentWillMount()

  在新节点插入 DOM 结构之前触发。
* componentDidMount()

  在新节点插入 DOM 结构之后触发。
* componentWillUnmount()

  在组件从 DOM 中移除时立刻触发
* shouldComponentUpdate(newProps, newState)

  这个方法在 componentWillUpdate（） 之前触发，给你一个机会返回 false 来取消更新组件，这意味着 render（）方法将不会被调用。这在性能关键型的应用场景中非常有用。当你认为变更的内容没什么特别或者没有重新渲染的需要时，可以实现该方法。要决定是否更新，只需比较newState参数和目前的状态 this.state的区别，以及newProps 参数和目前的属性 this.props 的区别。当然，也可以认为该组件是静态的而无需更新。

[React 生命周期](https://projects.wojtekmaj.pl/react-lifecycle-methods-diagram/)