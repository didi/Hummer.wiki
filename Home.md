## 简介
Hummer 是一套高性能高可用的跨端开发框架，一套代码可以同时支持开发 Android 和 iOS 应用。现已经支持 Vue/TypeScript/JavaScript 三种语法，面向大前端开发人员，总有一款适合你。

## 业务背景
过去两年是滴滴多赛道经营的重点时期。随着业务多品类、多场景的快速拓展，对研发团队的吞吐能力提出了更高的要求。如何在保持团队整体规模不变的前提下更高效地支撑业务的快速发展，成为了团队的首要考量，而跨端开发则成为了我们的首要选择。在调研了业界众多跨端方案之后，发现在包体积控制、整体稳定性，以及上手成本等方面，都无法很好地满足我们的需求。在此背景下，普惠泛前端团队和 R-Lab 泛前端团队进行了深入地合作，于 2018 年年底发起了 Hummer 跨端技术项目，旨在以较低成本的投入，产出一款具有高生产效率的动态化跨端开发框架，有效整合团队内部前端和终端开发资源，真正提升团队整体的开发效率。

## 技术优势
正如 Hummer（蜂鸟）的名字一样，具有小巧轻盈的体态，迅猛强健的翅膀，以及色彩艳丽的外表。
- **超轻量：** 小于 1M 的编译产物，能以极低的包体积成本接入到 App 中，打造极致轻量优势；
- **易上手：** Hummer API + Tenon Reactive Framework，兼顾客户端和前端的开发体验，造就极低的学习门槛；
- **高可用：** 已在滴滴内部多个业务中得到完整验证，整体 Crash 率低于 0.01%；
- **高性能：** 基于原生组件和模块，可以最大化利用原生渲染的性能优势以及平台能力；
- **跨平台：** 一套代码可以编译并运行于 iOS 和 Android 平台，使用 Tenon 可以快速兼容基于Vue 开发的 Web 应用；
- **动态化：** 利用 JavaScript 解释执行的特性，可以快速部署动态页面，配合Hummer Nest 平台可以实现云端发布；

## 架构设计
Hummer 整体的架构设计，请参见 [Hummer 架构设计](架构设计)。

## 开始使用
- 官方文档请访问 [Hummer 官网](https://hummer.didi.cn/)，点击[【快速开始】](https://hummer.didi.cn/doc#/zh-CN/)按钮。
- 想创建一个全新的 Hummer 跨端应用，请参考 [创建一个全新应用](https://hummer.didi.cn/doc#/zh-CN/new_project_doc)。
- 想在现有客户端项目中集成 Hummer 跨端框架，请参考 [Android 端接入文档](https://hummer.didi.cn/doc#/zh-CN/android_doc) 或 [iOS 端接入文档](https://hummer.didi.cn/doc#/zh-CN/ios_doc)。
- Hummer CLI 脚手架使用，请参考 [CLI 使用教程](https://hummer.didi.cn/doc#/zh-CN/cli_doc)。

## 关于我们
- Github 地址：https://github.com/didi/Hummer
- 欢迎加入我们的 QQ 交流群【Hummer&Tenon交流群】(851327307)，有任何 Hummer 使用上的问题和建议，都可以在群里直接反馈，我们会第一时间跟进。
<div style="height: 200px">    
 <img src="https://pt-starimg.didistatic.com/static/starimg/img/rvyykc2JhS1607601681131.png" height = "200" alt="QQ 交流群" />
</div>

- 欢迎关注【普惠产品技术团队】公众号，我们会在这里持续更新 Hummer 相关的技术文章和经验分享。
<div style="height: 200px">
 <img src="https://pt-starimg.didistatic.com/static/starimg/img/8Nk6ceaAkD1607601919167.jpg" height = "200" alt="普惠技术公众号" />
</div>