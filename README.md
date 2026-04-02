
# QML 从入门到精通：写给 CSS/HTML 开发者的教程

**注意：系列教程完全由 Claude Opus 大语言模型生成！AI 生成的内容可能存在错误，请勿全部相信！**

> **目标读者**：熟悉 HTML 结构、CSS 样式、基础 JavaScript 的前端开发者，希望快速上手 Qt/QML 桌面/嵌入式 UI 开发。

---

## 写在前面

如果你已经熟悉用 `<div>` 堆砌页面、用 CSS 调样式、用 JavaScript 处理事件，那么学习 QML 会有一种「似曾相识」的感觉——它们都在做同一件事：**描述 UI 长什么样、怎么动、怎么响应用户操作**。

QML（Qt Meta-object Language）是 Qt 框架的声明式 UI 语言，和 HTML+CSS 一样用声明的方式构建界面，但它运行在本地（Native），不依赖浏览器，可以直接调用 C++ 后端，非常适合桌面应用、嵌入式设备、车机系统等场景。

本系列教程采用「**对比学习**」策略——每个 QML 知识点都会和你熟悉的 HTML/CSS 概念并排对照，让你用最短时间建立完整的 QML 知识体系。

---

## 教程大纲

### 序章（本文）
- 教程背景与目标读者
- QML 与 HTML/CSS 的定位对比
- 开发环境准备（Qt Creator / qmllsp）
- 如何阅读本系列教程

---

### 第 1 章：初识 QML —— 它和 HTML 像在哪里？
| 内容 | HTML/CSS 对应概念 |
|------|-----------------|
| QML 文件结构 | HTML 文档结构 |
| `Item`、`Rectangle`、`Text` | `div`、`span`、`p` |
| 属性赋值语法 | CSS 属性 / HTML 属性 |
| 嵌套与父子关系 | DOM 树 |
| 第一个 QML 程序 | 第一个 HTML 页面 |

---

### 第 2 章：布局系统 —— 告别 float，拥抱声明式定位
| 内容 | HTML/CSS 对应概念 |
|------|-----------------|
| `x`, `y`, `width`, `height` | `position: absolute` |
| `anchors` 锚点布局 | `position: relative` + `margin` |
| `Row`、`Column`、`Grid` | `flex-direction: row/column` / CSS Grid |
| `Flow` 流式布局 | `flex-wrap` |
| `Layouts`（QtQuick.Layouts）| CSS Flexbox / Grid 完整版 |
| `Positioner` vs `Layout` 的区别 | Flexbox 容器 vs 独立定位 |

---

### 第 3 章：样式与视觉 —— CSS 属性在 QML 里的对应物
| 内容 | HTML/CSS 对应概念 |
|------|-----------------|
| 颜色（color / gradient） | `color` / `background` / `linear-gradient` |
| 边框与圆角 | `border` / `border-radius` |
| 阴影 | `box-shadow` / `text-shadow` |
| 图片与缩放模式 | `<img>` / `object-fit` |
| 字体与文本样式 | `font-family` / `font-size` / `text-align` |
| 透明度与混合模式 | `opacity` / `mix-blend-mode` |
| 裁剪与遮罩 | `clip-path` / `overflow: hidden` |
| `layer.enabled` 图层合成 | CSS `will-change` / GPU 加速 |

---

### 第 4 章：交互与事件 —— onclick 之外的世界
| 内容 | HTML/CSS 对应概念 |
|------|-----------------|
| `MouseArea` 鼠标事件 | `addEventListener('click', ...)` |
| `TapHandler`、`DragHandler`（Qt6）| Pointer Events API |
| 键盘焦点与 `Keys` | `onkeydown` / `focus()` |
| 触摸手势 | Touch Events |
| `HoverHandler` 悬停 | `:hover` 伪类 |
| 信号（Signal）与槽（Slot） | CustomEvent + dispatchEvent |
| `Connections` 跨组件通信 | EventBus 模式 |

---

### 第 5 章：动画与过渡 —— 比 CSS Animation 更强大
| 内容 | HTML/CSS 对应概念 |
|------|-----------------|
| `PropertyAnimation` 属性动画 | `transition` |
| `NumberAnimation`、`ColorAnimation` | `transition: width`, `transition: color` |
| `Behavior on` 隐式动画 | `transition: all` |
| `SequentialAnimation` 串行动画 | `animation` + `animation-delay` |
| `ParallelAnimation` 并行动画 | 多 `animation` 同时 |
| `SpringAnimation`、`SmoothedAnimation` | CSS 无对应 / JS spring 库 |
| `Animator`（GPU 线程动画）| CSS `transform` GPU 加速 |
| `Transition` 状态切换动画 | CSS `transition` on class change |
| `PathAnimation` 路径动画 | CSS `offset-path` |

---

### 第 6 章：状态机与数据绑定 —— Vue/React 的 QML 版本
| 内容 | HTML/CSS 对应概念 |
|------|-----------------|
| 属性绑定（`:`）| Vue `:bind` / React `{}` |
| `property` 自定义属性 | Vue `data()` / React `useState` |
| `alias` 属性别名 | Vue computed（简单版）|
| `State` 状态 | CSS class 切换 / Vue `v-if` |
| `StateGroup` 状态组 | 复合状态机 |
| `when` 条件绑定 | Vue `v-bind:class` 条件 |
| `PropertyChanges` | CSS class 对应属性集合 |

---

### 第 7 章：组件化开发 —— QML 的「Web Component」
| 内容 | HTML/CSS 对应概念 |
|------|-----------------|
| 独立 `.qml` 文件即组件 | Web Component / Vue SFC |
| 暴露属性（`property`）| `props` |
| 暴露信号（`signal`）| `$emit` / CustomEvent |
| 默认属性 `default property` | `<slot>` 默认插槽 |
| `Component` + `Loader` 动态加载 | 动态 `import()` / `v-if` |
| `id` 引用 | `ref` |
| `QtObject` 纯逻辑对象 | Vue `composable` / React Hook |
| 组件库实践 | Design System / Storybook 思路 |

---

### 第 8 章：模型与视图 —— 渲染列表的正确姿势
| 内容 | HTML/CSS 对应概念 |
|------|-----------------|
| `Repeater` 简单重复 | `v-for` / `Array.map` |
| `ListView` 虚拟滚动列表 | 虚拟滚动（Virtual List）|
| `GridView` 网格列表 | CSS Grid + 虚拟滚动 |
| `TableView`（Qt6）| HTML `<table>` / AG Grid |
| `ListModel` 内联数据 | 内联 JSON 数组 |
| `XmlListModel` | XML 数据源 |
| `delegate` 代理组件 | 列表项模板 `<template>` |
| `DelegateModel` 高级分组过滤 | 虚拟 DOM diff |
| 与 C++ 模型连接 | REST API + axios |

---

### 第 9 章：与 C++ 集成 —— QML 的「后端 API」
| 内容 | HTML/CSS 对应概念 |
|------|-----------------|
| `Q_PROPERTY` 暴露属性 | API 响应字段 |
| `Q_INVOKABLE` 暴露方法 | REST API 端点 |
| 信号暴露到 QML | WebSocket 推送事件 |
| `qmlRegisterType` 注册类型 | npm 包 / 全局组件注册 |
| `setContextProperty` 注入对象 | Vue `provide/inject` / React Context |
| `QAbstractListModel` 列表模型 | 分页 API + 状态管理 |
| 线程安全与 `QMetaObject::invokeMethod` | Web Worker + postMessage |

---

### 第 10 章：实战项目 —— 仿 VSCode 侧边栏文件树
- 需求分析与组件拆分
- 树形数据模型（C++ `QAbstractItemModel`）
- 递归 `TreeView`（Qt6）或 `ListView` 嵌套方案
- 图标、高亮、选中状态
- 右键菜单（`Menu` / `ContextMenu`）
- 键盘导航（`Keys`）
- 主题切换（`palette` / 动态属性）
- 完整代码与构建说明

---

## 开发环境准备

### 安装 Qt

推荐使用 **Qt 6.5+**（LTS），下载地址：https://www.qt.io/download

```bash
# 最小安装组件（在 Qt Online Installer 中勾选）
Qt 6.5.x
  ├── Desktop (MSVC 2019 / MinGW / GCC / Clang)
  ├── Qt Quick                ← 必选
  ├── Qt Quick Controls 2     ← 必选
  └── Qt Quick Layouts        ← 必选
```

### 编辑器推荐

| 编辑器 | 插件/功能 | 适合场景 |
|--------|-----------|----------|
| **Qt Creator** | 原生 QML 设计器、热重载 | 主力开发 |
| **VS Code** | `qml-language-server` 插件 | 轻量编辑 |
| **CLion** | Qt 插件 | CMake 项目 |

### 第一个验证程序

新建 `hello.qml`，内容如下：

```qml
import QtQuick
import QtQuick.Window

Window {
    visible: true
    width: 400
    height: 300
    title: "Hello QML"

    Text {
        anchors.centerIn: parent
        text: "你好，QML！"
        font.pixelSize: 24
    }
}
```

用 `qml hello.qml` 命令（需将 Qt bin 目录加入 PATH）直接运行，看到窗口即表示环境正常。

---

## 如何阅读本系列

- **每章**均以「HTML/CSS → QML」对照表开篇，快速建立映射认知
- **代码示例**均可独立运行，粘贴即用
- **💡 提示**块：类比 HTML/CSS 的关键洞见
- **⚠️ 陷阱**块：常见坑与和 Web 开发的显著差异
- **🔗 延伸**块：官方文档链接与进阶资料

---

> 准备好了吗？翻到 **[第 1 章](./第1章.md)** 开始你的 QML 之旅！
