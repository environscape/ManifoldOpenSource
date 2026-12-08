# Manifold已经移植到Europi和O_C模块上啦

现在，Coding Inspire 编码灵感模块化已经将Manifold的固件移植到了Europi和Ornament & Crime两个开源模块之上，以便于创造更好的模块生态，以及促进模块玩家间的交流与体验。

## Manifold固件在三个设备上的运行对比

| 项目 | O_C | Europi | Manifold |
| --- | --- | --- | --- |
| 操作逻辑 | 2x按钮 2x编码器 | 2x按钮 2x电位器 | 4x按钮 4x编码器 |
| 显示屏幕 | 128x64像素 | 128x32像素 | 128x64像素 |
| 输入接口 | 4xCV 4xTrigger | 1xCV 1xGate | 3xCV 3xGate |
| 输入CV范围 | 0-6v | 0-10v | 0-10v |
| 输出接口 | 4xCV | 6xCV | 6xCV |
| 输出电压 | 0-6v | 0-10v | 0-10v |
| 输出信号显示 | 无led | 有led | 有led |
| 预设存储数量 | 8(EEPROM限制) | 8 | 16 |
| 预设名称编辑 | 默认名称 | 默认名称 | 可编辑预设名称 |
| 同时运行模块数量 | 8 | 12 | 12 |
| 模块种类 | 20 | 20 | 20 |
| 预设生成功能 | 支持 | 支持 | 支持 |
| i2c扩展板支持 | 不支持 | 暂不支持 | 已经支持 |
| 升级固件方式 | 需要Teensy上传工具 | 直接UF2文件上传 | 直接UF2文件上传 |

## 操作示意图

**Europi操作示意图**

![Manifold4Europi 操作示意图](Manifold4Europi.png)

**O_C操作示意图**

![Manifold4O_C 操作示意图](Manifold4O_C.png)

**uO_C操作示意图**

![Manifold4uO_C 操作示意图](Manifold4uO_C.png)

## 固件下载与升级指南

| 模块 | 固件文件 | 升级指南 |
| --- | --- | --- |
| Europi | [Manifold4Europi_v1.1.uf2](Manifold4Europi_v1.1.uf2) | [Manifold4Europi_Firmware_Upgrade_Guide.md](Manifold4Europi_Firmware_Upgrade_Guide.md) |
| O_C/uO_C | [Manifold4O_C_v1.1.hex](Manifold4O_C_v1.1.hex) | [Manifold4O_C_Firmware_Upgrade_Guide.md](Manifold4O_C_Firmware_Upgrade_Guide.md) |

---

不过由于Europi和Ornament & Crime并非为了Manifold固件设计，操作上可能不是那么顺手，因此也不能百分百发挥Manifold固件的所有使用潜力；同时，由于大量diy产品采用的零件以及制造上的标准不一，可能导致在Europi与O_C本身模块上处理的信号存在干扰与波纹。因此如果您需要完美完整体验功能还需前往了解原版Manifold模块合成器。

## 关于原版Manifold模块

Manifold的操作逻辑基于12个并列的内部调制模块与对应的参数；
您可以自由路由这些内部模块之间的调制关系以及物理输入输出接口；
每个内部模块包含三个参数，两个输入，一个输出。

![Manifold原版简介](Manifold_Structure.png)
![Manifold原版预览](Manifold_Appearance.png)
- [Manifold原版说明书](https://environscape.github.io/CodingInspire/support/manual/Manifold_manual.html)

## 关于编码灵感模块化

以创新技术重塑声音创作的边界，通过精妙的硬件架构和调配机制，赋予模块强大的工作流与多面性。产品皆为灵活的声音工具，既能独立承担核心功能，亦可通过参数组合与模式切换，适配多样化的创作场景。以极简形态承载丰富可能性，借助便捷的连接与多样的方式，即可轻松编织模块网络，让灵感顺畅转化为音乐实验。以技术打破创作枷锁，让模块化回归纯粹的艺术表达。

- [前往官网](https://environscape.github.io/CodingInspire)
- [淘宝了解](https://m.tb.cn/h.SQfZFM67ZAOsRs2)
- [Perfect Circuit 完美电路商店](https://www.perfectcircuit.com/coding-inspire-modular)
