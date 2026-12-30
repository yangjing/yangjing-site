---
title: Rust：依赖注入
date: '2024-12-26 11:12:37'
url: 2024/12/26/Rust：依赖注入/
categories:
  - rust
tags:
  - rust
  - dependency-injection
  - macros
draft: true
---

**_TODO_**

依赖注入是一种设计模式，用于在运行时将依赖关系传递给对象。这有助于解耦代码，使代码更易于测试和重用。在 Rust 中实现依赖注入和 Java（Spring）不一样，Rust 中没有运行期反射，可以通过编译时（宏）和类型系统来实现。

## 依赖注入的思路

1. 通过声明宏来标记结构体为组件（`Component`），它可以被自动实例化并允许注入到其它组件
2. 结构体属性（字段）可以通过宏标记为依赖（`Dependency`），它们将被自动注入
3. 可以自动判断依赖顺序，并确保在依赖关系被注入之前，组件被创建

比如，对于一个服务组件：`AuthSvc`，它提供了用户认证的功能，需要依赖用户服务（`UserSvc`）和密码服务（`PwdSvc`）两个组件。我们可以通过如下方式来定义：

```rust
#[derive(Component, Clone)]
pub struct AuthSvc {
  #[component]
  user_svc: UserSvc,
  #[component]
  pwd_svc: PwdSvc,
}

#[derive(Component, Clone)]
pub struct UserSvc {
  #[component]
  db: Db, // UserSvc 还依赖数据库组件
}

#[derive(Component, Clone)]
pub struct PwdSvc {
  // ...
}
```

使用也非常简单，通过全局的 `Application` 对象来获取组件实例：

```rust
#[tokio::main]
async fn main() {
  // 初始化 Application 并注册组件
  Application::builder().build().await?;

  let auth_svc: AuthSvc = Application::global().component();
  // ....
}
```

## 实现

### 实现思路

Rust 是一门静态编译时语言，不支持运行时反射等动态特性，所以无法像 Java 那样通过反射来获取依赖关系。在技术上，做如下设计：

- 使用 [invertory](https://crates.io/crates/inventory) 以插件的形式来收集 **组件注册器** _（需要注意的是，插件注册是在静态生命器被构建，具体含义在讲到实现代码时会具体说明）_
- 会有一个全局单例的 `Application` 来保存所有组件实例
- **组件需要支持 `.clone()`，以便在注入时使用**

### Component 和组件注册器

TODO 派生宏： Component

TODO ComponentRegistrar

TODO invertory 的使用

## 下一步

自定义构造函数，比如：`new`，比如支持异步构造。
