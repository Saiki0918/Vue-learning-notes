# Vue3 学习笔记

本仓库用于整理 Vue3 从工程创建到组件开发的学习内容，配套思维导图和 XMind 文件，便于快速回顾知识结构。

## 思维导图

![Vue3 核心知识思维导图](./Vue3%20思维导图.png)

- [下载 XMind 思维导图](./Vue3%20思维导图.xmind)

## 内容概览

### 工程创建

- 使用 Vite 创建 Vue3 项目
- 了解 vue-cli、项目入口和 `createApp`
- 配置 TypeScript、路由、Pinia、ESLint 等开发能力

### Vue3 核心语法

- Options API 与 Composition API
- `setup` 和 `<script setup>`
- `ref`、`reactive`、`toRefs`、`toRef`
- `computed`、`watch`、`watchEffect`
- 模板 ref、props、生命周期和自定义 Hook

### 路由

- Vue Router 4 基础配置
- history 与 hash 工作模式
- 命名路由、嵌套路由和路由传参
- 路由 props、replace、编程式导航和重定向

### Pinia 状态管理

- Store、state、getters 和 actions
- 读取与修改共享状态
- `storeToRefs`、`$subscribe` 和组合式 Store

### 组件通信

- props、自定义事件和 `mitt`
- 组件 `v-model`
- `$attrs`、`$refs`、`$parent`
- `provide`、`inject`、Pinia 和 slot

### 高级响应式 API

- `shallowRef`、`shallowReactive`
- `readonly`、`shallowReadonly`
- `toRaw`、`markRaw`
- `customRef` 和防抖等自定义响应式逻辑

### Vue3 新组件与变化

- `Teleport`：移动组件的 DOM 结构
- `Suspense`：处理异步组件加载状态
- 应用级 API：`app.component`、`app.use`、`app.mount` 等
- Vue3 过渡、`v-model` 和实例 API 的变化

