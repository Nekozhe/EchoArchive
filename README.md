# 回声档案（EchoArchive）

> 鸿蒙高级应用开发工程师认证 · 期末大作业（主题一：迷雾档案 · 校园线索推理与多结局探索）

一个运行在 HarmonyOS 上的**单机校园推理应用**。玩家受辅导员委托调查一起实验室原型机失窃案，在 3 个场景中探索取证、盘问 4 名关系人，把线索放入推理槽验证假设，最终指认嫌疑人并进入不同结局。项目为**独立完成**。

## 功能概览

| 模块 | 说明 |
| --- | --- |
| 委托与开场 | 案件简报、开新档 / 继续上局 |
| 场景探索 | 3 个可探索场景，热点取证，节点带前置条件 |
| 线索板 | 线索卡收集、详情查看、关键线索标记 |
| 盘问对话 | 对话树 + 出示线索解锁新分支 |
| 推理台 | 人物 / 时段 / 物证三槽位组合校验，错误可重试 |
| 结局系统 | 3 种条件触发的结局 + 推理复盘 |
| 存档 | 自动保存进度，退出应用进程后重新打开可恢复 |

## 开发环境

| 项 | 版本 |
| --- | --- |
| 开发工具 | DevEco Studio 26.0.0.821 (Windows) |
| SDK | HarmonyOS SDK 6.1.1(24)，compatibleSdkVersion 6.1.1(24) / targetSdkVersion 26.0.0 |
| 运行设备 | DevEco 自带模拟器（API 26，127.0.0.1:5555） |
| 工程模型 | Stage 模型 |
| 语言 | ArkTS / ArkUI |

## 运行方法

1. DevEco Studio 打开本目录（`File > Open`），等待 `Sync` 完成。
2. 启动模拟器：`Tools > Device Manager`，选择 API 26 模拟器并启动。
3. 选择 `entry` 模块，点击 `Run 'entry'`。
4. 应用启动后进入委托页。

## 运行效果

| 首页 | 场景探索 | 对话（含人物立绘） |
| --- | --- | --- |
| ![首页](docs/images/01-index.jpeg) | ![场景](docs/images/02-scene-lab.jpeg) | ![对话](docs/images/03-dialog.jpeg) |

| 线索板 | 推理台 | 结局 |
| --- | --- | --- |
| ![线索板](docs/images/05-clueboard.jpeg) | ![推理台](docs/images/06-deduction.jpeg) | ![结局](docs/images/07-ending.jpeg) |

**杀进程后重启，进度完整恢复**（8/8 线索、10 个节点、已完成指认）：

![恢复](docs/images/08-restore.jpeg)

## 运行录屏

<video src="https://github.com/Nekozhe/EchoArchive/raw/main/docs/video/demo.mp4" controls width="320"></video>

▶ 若上方播放器不显示，点这里：[demo.mp4](docs/video/demo.mp4)（1 分 35 秒：探索 → 取证 → 推理 → 结局 → 杀进程后重启恢复）

<a href="docs/video/demo.mp4"><img src="docs/video/demo-cover.jpg" width="300" alt="运行录屏封面：结局一·焊点"></a>

下面是录屏中的一个片段（推理台提交 → 进入结局一）：

<img src="docs/video/demo-preview.gif" width="300" alt="录屏片段：推理提交到结局">

## 单元测试

`entry/src/ohosTest/ets/test/GameLogic.test.ets`，6 条用例覆盖正常 / 边界 / 异常，在 API 26 模拟器上实测全部通过：

![测试结果](docs/images/09-test-result.png)

运行方式：DevEco 中右键 `GameLogic.test.ets` → `Run 'GameLogic.test.ets'`。

## 目录结构

```
EchoArchive/
├── AppScope/                 # 应用级配置与资源
├── entry/                    # 主模块
│   └── src/
│       ├── main/ets/         # ArkTS 源码
│       │   ├── common/       # 配色与尺寸常量
│       │   ├── data/         # 案情数据（线索/事件/对话/结局）
│       │   ├── logic/        # 纯函数业务规则
│       │   ├── model/        # 数据类型定义
│       │   ├── pages/        # 5 个页面
│       │   └── service/      # Preferences 存档服务
│       └── ohosTest/         # 单元测试（hypium）
├── docs/                     # 设计文档与截图
│   ├── 01-方案提案.md
│   ├── 02-需求说明书.docx
│   ├── images/               # 运行截图
│   └── video/demo.mp4        # 运行录屏
├── hvigor/                   # 构建脚本配置
└── README.md
```

## 文档

- [方案提案](docs/01-方案提案.md)：案件设定、事件节点、线索表、结局判定、技术方案
- [软件需求说明书](docs/02-需求说明书.docx)：功能需求、数据与状态、边界异常、验收标准
- [期末大作业个人报告](docs/鸿蒙高级应用开发工程师认证-20230313204-傅哲-期末大作业报告.docx)：六章，含架构图、流程图、测试记录与个人总结

## 进度

- [x] 仓库初始化与方案设计
- [x] DevEco 工程搭建
- [x] 存档层与页面骨架
- [x] 场景探索与线索板
- [x] 对话与推理校验
- [x] 结局与异常处理
- [x] 单元测试（6 条，模拟器实测通过）
- [ ] 运行录屏与截图
- [ ] 个人报告

## 作者

- **GitHub**：[@Nekozhe](https://github.com/Nekozhe)
- 完成方式：独立完成

