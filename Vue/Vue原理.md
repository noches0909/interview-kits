# Vue 原理

先看总览更容易建立直觉：[前端框架原理通俗版](../Framework/前端框架原理通俗版.md)

Vue 最核心的一句话：

```txt
数据被读取时收集依赖，数据被修改时触发依赖。
```

所以 Vue 的更新不是先从“整棵组件树重新算一遍”开始，而是先知道“哪个响应式数据影响了哪些 effect”。

## 更新流程

```txt
组件渲染
-> render effect 执行
-> 读取 ref/reactive，触发依赖收集
-> 修改响应式数据，触发相关 effect
-> scheduler 去重并批量刷新
-> render 生成新 VNode
-> patch + diff 更新 DOM
```

## 1. 响应式

`reactive` 会用 Proxy 包裹对象，`ref` 会把值包成带 `.value` 的响应式对象。

它们的关键能力是拦截读取和修改：

```txt
get：有人读我，记录一下是谁在读。
set：我变了，通知之前读过我的人。
```

这里的“谁”通常就是 effect。组件渲染本身就是一个 render effect。

## 2. effect

effect 可以理解为一段会自动重新执行的函数。

组件初次渲染时，Vue 会执行组件的 render effect。这个过程中如果读到了响应式数据，Vue 就会建立关系：

```txt
响应式数据 -> render effect
```

之后这个数据变化，Vue 就知道应该通知哪个 render effect。

这就是 Vue 更新比较精准的根源：它不是完全靠猜，而是先记过依赖账。

## 3. scheduler

如果一次事件里连续修改多次数据，Vue 不会每改一次就立刻刷新 DOM。

它会把相关 effect 放进 job 队列，去重后在微任务里统一执行。`nextTick` 本质上就是让你等 Vue 这一轮 DOM 刷新完成以后再拿结果。

可以这样记：

```txt
同步代码先跑完，Vue 攒一批更新，下一轮微任务统一刷新。
```

## 4. render 和 patch

Vue 组件更新时，会重新执行 render，生成新的 VNode 树，然后调用 patch：

```txt
patch(oldVNode, newVNode, container)
```

patch 会比较新旧 VNode，判断哪些 DOM 可以复用，哪些属性要更新，哪些节点要移动、插入或删除。

更详细看：[VDOM 与 diff](../Framework/VDOM&diff.md)

## patchFlag & block tree

Vue3 的强项之一是编译优化。

模板在编译成 render 函数时，Vue 能提前看出哪些地方是静态的，哪些地方是动态的。

### 静态提升

完全不会变化的节点，会被提升到 render 函数外面。以后组件更新时，这些静态 VNode 可以复用，不用每次重新创建。

### patchFlag

动态节点会带上 patchFlag，告诉运行时“这里可能变的是文本、class、style，还是 props”。

这样 patch 时就不用从头猜一遍，而是可以直接按标记更新。

### block tree

Vue 会把动态节点收集到 block 里。更新时重点遍历动态节点，而不是对整棵树做完整 diff。

可以这样记：

```txt
patchFlag 告诉你哪里会变，block tree 把会变的地方集中起来。
```

## 与 React 的原理差异

1. Vue 的起点是响应式依赖；React 的起点是状态更新后重新计算 UI。
2. Vue 会通过 Proxy + effect 记录数据被谁使用；React 默认不做这种运行时依赖追踪。
3. Vue 的 scheduler 主要批量处理 effect job；React 的 scheduler 和 Fiber 深度绑定，支持更复杂的优先级和可中断渲染。
4. Vue 的模板编译器能直接给运行时提示，比如 patchFlag、block tree、静态提升。

可以简单记：

```txt
Vue：先记谁用过数据，变了通知谁。
React：状态变了重新算 UI，再靠调度和 diff 控制成本。
```

## 面试回答模板

如果被问 Vue 更新原理，可以这样答：

> Vue3 基于 Proxy 做响应式。组件渲染时，render 会作为 effect 执行，读取 ref 或 reactive 时会触发依赖收集。响应式数据修改后，会触发相关 effect，Vue 把这些更新放进 scheduler 队列里去重，并在微任务中批量刷新。刷新时重新执行 render 生成新 VNode，再通过 patch 和 diff 更新真实 DOM。Vue3 还会通过静态提升、patchFlag、block tree 减少运行时 diff 成本。
