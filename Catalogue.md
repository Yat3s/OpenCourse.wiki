此文档整体涵盖所有的课程目录


- [项目概要 / OUTLINE](https://github.com/Yat3s/OpenCourse/wiki/Catalogue#%E9%A1%B9%E7%9B%AE%E6%A6%82%E8%A6%81--outline)
- [基础底层搭建 / SETUP](https://github.com/Yat3s/OpenCourse/wiki/Catalogue#%E5%9F%BA%E7%A1%80%E5%BA%95%E5%B1%82%E6%90%AD%E5%BB%BA--setup)
- [功能设计&开发 / SPECIFICATION](https://github.com/Yat3s/OpenCourse/wiki/Catalogue#%E5%8A%9F%E8%83%BD%E8%AE%BE%E8%AE%A1%E5%BC%80%E5%8F%91--specification)
- [其他设计 / PROBLEMS](https://github.com/Yat3s/OpenCourse/wiki/Catalogue#%E5%85%B6%E4%BB%96%E8%AE%BE%E8%AE%A1--problems)
- [测试上线 / RELEASE & TESTING](https://github.com/Yat3s/OpenCourse/wiki/Catalogue#%E6%B5%8B%E8%AF%95%E4%B8%8A%E7%BA%BF--release--testing)

***

### 项目概要 / OUTLINE
- **`Lesson 1`** **我们将开发一个什么样的玩意** 
 - Demo的演示
 - 根据Demo讲解整个项目的功能  

- **`Lesson 2`** **如何设计出一份好的文档**
 - 为什么要有PRD文档和架构文档？
 - 简要的展示一下整个项目的PRD文档和项目架构文档
 - 简要的概括如何设计一份PRD文档和架构文档

- **`Lesson 3`** **如何根据PRD设计原型图 & UI** 
 - 为什么要有原型图/UI图？
 - 简要概括如何设计原型图/UI图

- **`Lesson 4`** **项目所用到的第三方框架&知识点**
 - MVP模式的简要概括和Google的android-architecture
 - RxJava/Retrofit/RxBus/GreenDao/OkHttp3等简要介绍

***
### 基础底层搭建 / SETUP
- **`Lesson 5-6`** **工欲善其事必先利其器**
 - Android Studio 快键键/插件/工具等介绍
 - Gradle的优化和加速技巧

- **`Lesson 7`** **底层的搭建的重要性**
 - 开始我们的项目的新建 - `development start`
 - 结合架构文档概述如何架构好整个项目
 - 结合架构文档概述项目分包的理念

- **`Lesson 8-9`** **底层搭建**
 - Common/Model/View/Presenter层涵盖哪些内容
 - Network网络层的搭建

***
### 功能设计&开发 / SPECIFICATION
- **`Lesson 10-12`** **授权相关功能设计和开发**
 - 授权功能的实现思路
 - 搭建登录注册页面和功能实现
 - 总结如何实现一些好玩又优雅的注册登录功能

- **`Lesson 13-15`** **主流Feed功能**
 - 主流Feed功能设计思路
 - 手把手搭建通用的下拉刷新/加载的列表控件
 - 主流Feed的页面和功能实现
 - 总结如何高效开发一个列表页

- **`Lesson 16-18`** **房间简介功能**
 - 房间简介功能设计思路
 - 搭建简介页面和功能实现
 - 总结如何优雅的设计和实现长页面

- **`Lesson 19-20`** **个人Profile功能**
 - Profile页的设计思路
 - 搭建Profile页面和功能实现
 - 如何优雅的同步和缓存个人信息

- **`Lesson 21-24`** **房间功能**
 - 房间功能演示和设计思路
 - 房间功能页面和功能实现
 - 总结设计该页面出现的若干问题：Fragment切换相关/任务调度相关/高效动画实现

- **`Lesson 25-26`** **其他功能**
 - 设置功能页面和功能实现
 - 通知功能页面和功能实现

***
### 其他设计 / PROBLEMS
- **`Lesson 27-28`** **全局异常处理**
 - 为什么要处理异常
 - 如何设计全局异常处理
 - 如何减少异常导致的crash出现
 - Bugly的使用

- **`Lesson 29-30`** **缓存设计**
 - 为什么要设计应用缓存
 - 缓存的设计思路和策略
 - 简单的缓存设计实现
 - 总结如何做到全局的缓存设计

- **`Lesson 31-33`** **数据统计&社会化分享**
 - 数据统计的重要性
 - 结合TalkingData/Umeng实现数据统计功能
 - 结合UmengSDK实现各大平台的分享

- **`Lesson 34`** **问题解决**
 - OOM问题是如何出现的 & 如何避免OOM问题的出现
 - 如何优化APK的大小
 - 其他问题【待定】

***
### 测试上线 / RELEASE & TESTING
- **`Lesson 35`** **单元测试**
 - 为什么要有单元测试和单元测试的重要性
 - 如何写单元测试
 - 结合JUnit等测试框架实现简单的测试


- **`Lesson 36`** **编译混淆**
 - 如何配置Proguard规则
 - 可能出现的一些问题

- **`Lesson 37`** **发布上线**
 - 如何生成release应用
 - 如何多渠道打包应用
 - 如何把应用上传到各大应用市场
