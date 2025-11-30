# React 原理

状态更新 -> 调度（scheduler）-> Fiber 渲染构建 workinProgress 树 -> 比较 diff -> commit 阶段 dom 更新

**状态更新：**

setState 等方法触发

**触发更新任务：**

React 内部会生成一个对应的更新任务，放到 scheduler 调度队列里按优先级渲染

**渲染阶段：**

以 Fiber 树为基础，从根部开始运行组件函数，得到新的虚拟节点。

构建出新的 Fiber 树，在这个过程中进行 diff，标记每个 Fiber 需要的操作

**提交阶段：**

这一阶段是同步的，新 Fiber 树准备好后，会一次性更新到真实 DOM。

## Fiber

虚拟 DOM 树的一个可拆分、可中断的执行单元结构，每个 Fiber 通常包含各种节点类型，以及他相关联的节点，各种链表的指针，优先级调度信息等。

为了支持可中断渲染引入的 Fiber 架构，渲染时可以不一次性深度递归，而是切成一块块工作，并且中间可以插入高优先级任务（用户输入）

## diff

[关于虚拟 DOM 和 diff 更详细的记录](../JS/VDOM&diff.md)

## 与 Vue 的原理差异

1. React 的核心理念是：UI = render(props, state)，状态更新不做依赖跟踪，以 Fiber 树为单位，更新走一遍
2. 调度是架构的核心，渲染可中断，默认父变子也变
3. 虚拟 DOM 结构绑定 Fiber 架构，默认自上而下重渲染

## React Compiler

React Compiler 是 React19 的自**动化编译器**，特点是在构建阶段分析组件依赖，自动插入 memo 化逻辑，从而减少不必要的重渲染。

**过往痛点**：父组件修改 state，导致所有子组件重新渲染，被迫添加 React.memo、useMemo、useCallback 写法。

React Compiler 可以省去我们写这些的操作，会自动进行分析和优化。

**核心能力：**

1. 自动追踪依赖：在构建阶段通过**静态分析**组件的 props、state，判断哪些值和函数需要缓存

2. 自动插入 memo 逻辑和稳定函数引用（React.memo、useMemo、useCallback）

3. 自动 props-level 优化：以前只是去比较值是否相同，现在会分析 prop 内部，按字段级别追踪

### 为什么能做到？

Hooks、闭包、JS 执行模式都被视作“数据流”，在构建阶段进行静态分析，并进行行为预测。

无法优化：动态来源数据、非纯函数组件，非稳定 Class、负责的 return 和 Hook 调用。

### 和 Vue 的响应式的区别？

Vue：运行时依赖追踪，依靠 Proxy 监听，有变化自动更新。

React Compiler：构建时静态分析依赖关系后，自动生成优化后的 React 代码。
