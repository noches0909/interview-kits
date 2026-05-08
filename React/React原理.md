# React 原理

先看总览更容易建立直觉：[前端框架原理通俗版](../Framework/前端框架原理通俗版.md)

React 最核心的一句话：

```txt
UI = render(state, props)
```

状态变了，React 倾向于重新执行组件函数，重新算出一份 UI 描述。然后它再用 Fiber、scheduler、diff、commit 这套流程，把“重新计算 UI”这件事拆得更可控。

## 更新流程

```txt
状态更新
-> 创建 update
-> scheduler 按优先级调度
-> render 阶段构建 workInProgress Fiber 树
-> diff 标记副作用
-> commit 阶段同步更新 DOM
```

## 1. 状态更新

`setState`、`useState` 的 setter、`useReducer` 的 dispatch 等，都会创建一次 update。

这个 update 不是马上把 DOM 改掉，而是先进入 React 的更新队列。React 会根据当前任务优先级、是否处于并发渲染等情况，决定什么时候开始处理。

## 2. 调度

React 的调度不是为了“让代码更绕”，而是为了解决一个朴素问题：

**如果一次渲染很重，不能一直霸占主线程。**

Fiber 把渲染拆成一个个小工作单元。低优先级的渲染可以先算一段，遇到用户输入这类高优先级任务时让出来，之后再继续。

这也是 React 和很多传统同步渲染框架的关键差异：React 不只是关心“怎么更新”，还关心“什么时候更新更合适”。

## 3. render 阶段

render 阶段会从根 Fiber 开始，重新执行相关组件函数，得到新的 React Element，再构建一棵 `workInProgress` Fiber 树。

这个阶段主要做两件事：

1. 计算新 UI 长什么样。
2. 和旧 Fiber 对比，标记哪些地方之后需要插入、删除、更新。

render 阶段可以被中断，所以这里不能直接改 DOM。如果改到一半被打断，页面就会进入不一致状态。

## 4. commit 阶段

当新的 Fiber 树准备好以后，React 会进入 commit 阶段。

commit 阶段是同步的，会把 render 阶段标记好的副作用一次性提交到真实 DOM。这里会执行 DOM 变更、ref 更新、生命周期、`useLayoutEffect`，之后再安排 `useEffect`。

## Fiber

Fiber 可以理解成 React 为每个组件或节点建立的工作单元。

每个 Fiber 上会记录：

- 节点类型，比如函数组件、原生 DOM 节点。
- 组件的 props、state、effect 等信息。
- 指向父、子、兄弟 Fiber 的指针。
- 本次更新需要执行的操作标记。
- 和优先级、调度相关的信息。

以前可以粗略理解成“递归更新一棵树”，Fiber 之后更像“遍历一条可暂停、可恢复的工作链”。

## 为什么父组件更新，子组件也容易重新 render？

因为 React 默认是重新执行组件函数来得到新 UI。

父组件 state 变了，父组件函数重新执行，里面写的子组件 JSX 也会重新创建一遍。React 会继续判断子组件是否需要更新。

如果子组件没有 memo，通常也会跟着重新执行。`React.memo`、`useMemo`、`useCallback` 的作用，就是帮助 React 判断某些结果或引用可以复用，减少不必要的重新计算。

## diff

更详细看：[VDOM 与 diff](../Framework/VDOM&diff.md)

React diff 的关键假设：

1. 不跨层级比较。
2. 类型不同直接替换。
3. 同层列表依赖 key 判断复用、移动、删除、插入。

这不是为了找数学意义上的最优解，而是为了在真实 UI 场景里用足够低的成本得到足够好的更新策略。

## 与 Vue 的原理差异

1. React 的起点是重新计算组件 UI；Vue 的起点是响应式依赖触发 effect。
2. React 不默认追踪每个 state 字段被模板哪里用到；Vue 会在运行时通过 Proxy 收集依赖。
3. React 的调度能力更核心，Fiber 让渲染可以拆分、暂停、恢复。
4. Vue 的编译优化更直接，比如 patchFlag、block tree、静态提升。

可以简单记：

```txt
React：状态变了，重新算 UI，再优化怎么少算、少改。
Vue：数据被谁用过先记账，变了就通知谁。
```

## React Compiler

React Compiler 是 React 的自动优化编译器。它会在构建阶段分析组件里的数据流，尽量自动做 memo 化，减少手写 `React.memo`、`useMemo`、`useCallback` 的心智负担。

过去的痛点是：

```txt
父组件更新
-> 子组件也重新 render
-> 为了优化到处写 memo/useMemo/useCallback
-> 代码变吵，而且容易写错
```

React Compiler 想做的是：让编译器自动判断哪些值、函数、JSX 结果可以复用。

### 和 Vue 响应式的区别

Vue 是运行时依赖追踪：

```txt
读取数据时收集依赖，修改数据时触发依赖。
```

React Compiler 是编译时静态分析：

```txt
构建阶段分析组件数据流，提前生成更容易复用的代码。
```

所以它不是把 React 变成 Vue，而是在 React 的“重新计算 UI”模型上，自动补很多过去需要手写的优化。

## 面试回答模板

如果被问 React 更新原理，可以这样答：

> React 状态更新后会创建 update，进入调度流程。render 阶段基于 Fiber 构建 workInProgress 树，可以被中断，在这个过程中执行组件函数并 diff，标记需要更新的副作用。等新树准备好后进入 commit 阶段，同步把变更提交到真实 DOM。React 的特点是以重新计算 UI 为核心，再通过 Fiber 调度、diff 和 memo 控制性能。
