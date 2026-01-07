# JDK CRaC 研究项目

本项目专注于 JDK CRaC (Coordinated Restore at Checkpoint) 技术的深度研究与分析，主要关注 CRaC 在 Java NIO、Socket、中间件等场景下的实现机制与异常处理。

## 项目概述

CRaC 是 Java 的一项创新技术，允许应用程序在运行时保存检查点(checkpoint)并在后续恢复(restore)，从而实现快速启动和状态恢复。本项目深入分析了 CRaC 的核心实现机制，特别是在网络 I/O 和中间件场景下的行为。

## 研究文档

### 核心分析

- **[CRaC_Checkpoint_Socket异常深度分析](CRaC_Checkpoint_Socket异常深度分析.md)**
  深入分析 CRaC 在 checkpoint/restore 过程中 Socket 处理的异常情况与解决方案

- **[CRaC_模块设计分析_API与实现分离](CRaC_模块设计分析_API与实现分离.md)**
  探讨 CRaC 模块的架构设计，特别是 API 层与实现层的分离机制

- **[CRaC_NIO_监听套接字重开机制分析](CRaC_NIO_监听套接字重开机制分析.md)**
  分析 CRaC 如何处理 NIO 监听套接字的恢复与重连机制

### Java NIO 机制研究

- **[Java_NIO_中断机制深度解析](Java_NIO_中断机制深度解析.md)**
  详细解析 Java NIO 的中断机制及其在 CRaC 场景下的影响

- **[Java_NIO_类层次结构与职责分析](Java_NIO_类层次结构与职责分析.md)**
  分析 Java NIO 核心类的层次结构与职责划分

- **[Java_NIO_SelectionKey管理机制分析](Java_NIO_SelectionKey管理机制分析.md)**
  研究 SelectionKey 的生命周期管理与状态维护机制

### 中间件集成

- **[中间件完整性检查实现](中间件完整性检查实现.md)**
  探讨中间件在 CRaC 环境下的完整性检查机制与最佳实践

## 技术栈

- Java JDK (with CRaC support)
- Java NIO
- Socket Programming
- Middleware Systems

## 使用说明

本项目的文档均以 Markdown 格式编写，建议使用支持 Markdown 的阅读器或 IDE 进行查看。

按以下顺序阅读可获得更好的理解：

1. Java NIO 基础机制（类层次结构、SelectionKey 管理、中断机制）
2. CRaC 核心实现（模块设计、API 与实现分离）
3. CRaC 应用场景（Socket 异常、NIO 套接字重开）
4. 中间件集成实践

## 贡献指南

欢迎提交 Issue 和 Pull Request 来完善本项目的研究内容。

## 许可证

本项目文档仅供研究参考。

## 相关资源

- [CRaC Project](https://github.com/CRaC/openjdk-crac)
- [JDK CRaC Documentation](https://docs.azul.com/crac/)
