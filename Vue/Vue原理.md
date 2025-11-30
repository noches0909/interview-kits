# Vue 原理

Proxy 响应式追踪依赖 -> 数据变更触发 effect -> 调度器合并任务 -> 渲染函数生成 VDOM -> patch+diff

**响应式追踪**

Vue 将响应式追踪放在了最开始，清楚了依赖关系，数据改变后就能较为精准的重新渲染和 diff

- 组件里 reactive()、ref()创建的状态会被 Proxy 包裹监听变为响应式
- 初次渲染时，渲染函数会作为一个 effect 执行，每当触发 get 时，依赖就会收集这个 effect 函数

**触发 effect**

修改响应式数据时，Proxy 的 set 会通知到相关的 effect，对应组件的渲染 effect 会放进一个 job 队列去重

**调度刷新**

Vue 有一个 scheduler，使用异步队列+微任务（nextTick），多次修改数据会同意在下一轮 tick 批零更新一次

**渲染&diff**

组件的渲染函数重新执行，生成新的 VNode 树，调用 patch（oldVnode、newVNode、container）做 diff

Vue3 的编译器会加上 patchFlag + block tree，尽量只比较实际的变更

## patchFlag & block tree

Vue3 会将动态节点专门拉出来到一个 block 列表里，diff 时，Vue3 不会去 diff 整颗树，只会 diff block tree，

template 在被编译为 render 函数时，Vue3 会通过 patchFlag 动态节点打上标记来判断哪些属性会变

静态节点只创建一次，会被提升到 render 外，进行复用，动态节点依靠 patchFlag 进行更新。

## diff

[关于虚拟 DOM 和 diff 更详细的记录](../JS/VDOM&diff.md)

## 与 React 的原理差异

1. Vue3 的核心理念是响应式系统+声明式模板，通过 Proxy+effect 精准追踪依赖，只重新执行相应的 render。
2. 调度器主要是在响应式 effect 级别，更新基于 job 队列和微任务批量处理
3. 虚拟 DOM 结构更偏渲染描述和编译优化
