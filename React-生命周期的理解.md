* componentWillUpdate()
* * 当组件再次渲染时，在 render() 方法前调用（props或state发生改变时会触发该方法）
* componentDidUpdate()
* * 在 render() 函数执行完毕，且更新的组件已被同步到 DOM 后立即调用。该方法不会在初始化渲染时触发
* componentWillMount()
* * 在新节点插入 DOM 结构之前触发。
* componentDidMount()
* * 在新节点插入 DOM 结构之后触发。
* componentWillUnmount()
* * 在组件从 DOM 中移除时立刻触发
* shouldComponentUpdate(newProps, newState)
* * 这个方法在 componentWillUpdate（） 之前触发，给你一个机会返回 false 来取消更新组件，这意味着 render（）方法将不会被调用。这在性能关键型的应用场景中非常有用。当你认为变更的内容没什么特别或者没有重新渲染的需要时，可以实现该方法。要决定是否更新，只需比较newState参数和目前的状态 this.state的区别，以及newProps 参数和目前的属性 this.props 的区别。当然，也可以认为该组件是静态的而无需更新。

[React 生命周期](https://projects.wojtekmaj.pl/react-lifecycle-methods-diagram/)