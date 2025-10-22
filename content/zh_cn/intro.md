Introduction
简介
============

In the modern era, software is commonly delivered as a service: called *web apps*, or *software-as-a-service*.
如今，软件通常会作为一种服务来交付，它们被称为网络应用程序，或软件即服务（SaaS）。

The twelve-factor app is a methodology for building software-as-a-service apps that:
12-Factor 为构建如下的 SaaS 应用提供了方法论：

* Use **declarative** formats for setup automation, to minimize time and cost for new developers joining the project;
* 使用**标准化**流程自动配置，从而使新的开发者花费最少的学习成本加入这个项目。

* Have a **clean contract** with the underlying operating system, offering **maximum portability** between execution environments;
* 和操作系统之间尽可能的**划清界限**，在各个系统中提供**最大的可移植性**。

* Are suitable for **deployment** on modern **cloud platforms**, obviating the need for servers and systems administration;
* 适合**部署**在现代的**云计算平台**，从而在服务器和系统管理方面节省资源。

* **Minimize divergence** between development and production, enabling **continuous deployment** for maximum agility;
* 将开发环境和生产环境的**差异降至最低**，并使用**持续交付**实施敏ge开发。

* And can **scale up** without significant changes to tooling, architecture, or development practices.
* 可以在工具、架构和开发流程不发生明显变化的前提下实现**扩展**。

The twelve-factor methodology can be applied to apps written in any programming language, and which use any combination of backing services (database, queue, memory cache, etc).
这套理论适用于任意语言和后端服务（数据库、消息队列、缓存等）开发的应用程序。
