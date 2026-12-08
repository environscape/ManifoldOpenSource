# Manifold已经移植到Europi和O_C模块上啦
# Manifold has been ported to the Europi and O_C modules.

现在，Coding Inspire 编码灵感模块化已经将Manifold的固件移植到了Europi和Ornament & Crime两个开源模块之上，以便于创造更好的模块生态，以及促进模块玩家间的交流与体验。
Coding Inspire has now ported the Manifold firmware to the Europi and Ornament & Crime open-source modules, so that we can build a better modular ecosystem and make it easier for players to exchange ideas and share experiences.

## Manifold固件在三个设备上的运行对比
## How the Manifold firmware runs on the three devices

| 项目 / Item | O_C | Europi | Manifold |
| --- | --- | --- | --- |
| 操作逻辑 / Controls | 2x按钮 2x编码器 / 2 buttons, 2 encoders | 2x按钮 2x电位器 / 2 buttons, 2 pots | 4x按钮 4x编码器 / 4 buttons, 4 encoders |
| 显示屏幕 / Display | 128x64像素 / 128x64 px | 128x32像素 / 128x32 px | 128x64像素 / 128x64 px |
| 输入接口 / Inputs | 4xCV 4xTrigger | 1xCV 1xGate | 3xCV 3xGate |
| 输入CV范围 / CV input range | 0-6v | 0-10v | 0-10v |
| 输出接口 / Outputs | 4xCV | 6xCV | 6xCV |
| 输出电压 / Output voltage | 0-6v | 0-10v | 0-10v |
| 输出信号显示 / Output LED | 无led / No LED | 有led / LED | 有led / LED |
| 预设存储数量 / Preset slots | 8(EEPROM限制) / 8 (EEPROM limit) | 8 | 16 |
| 预设名称编辑 / Preset naming | 默认名称 / Default name | 默认名称 / Default name | 可编辑预设名称 / Editable name |
| 同时运行模块数量 / Active modules | 8 | 12 | 12 |
| 模块种类 / Module types | 20 | 20 | 20 |
| 预设生成功能 / Random preset | 支持 / Supported | 支持 / Supported | 支持 / Supported |
| i2c扩展板支持 / I²C expansion | 不支持 / Not supported | 暂不支持 / Not yet supported | 已经支持 / Supported |
| 升级固件方式 / Firmware update | 需要Teensy上传工具 / Needs Teensy Loader | 直接UF2文件上传 / Drag UF2 file | 直接UF2文件上传 / Drag UF2 file |

## 操作示意图
## Operation diagrams

**Europi操作示意图 / Europi diagram**

![Manifold4Europi 操作示意图](Manifold4Europi.png)

**O_C操作示意图 / O_C diagram**

![Manifold4O_C 操作示意图](Manifold4O_C.png)

**uO_C操作示意图 / uO_C diagram**

![Manifold4uO_C 操作示意图](Manifold4uO_C.png)

## 固件下载与升级指南
## Firmware download & upgrade guide

| 模块 / Module | 固件文件 / Firmware | 升级指南 / Guide |
| --- | --- | --- |
| Europi | [Manifold4Europi_v1.1.uf2](Manifold4Europi_v1.1.uf2) | [Manifold4Europi_Firmware_Upgrade_Guide.md](Manifold4Europi_Firmware_Upgrade_Guide.md) |
| O_C/uO_C | [Manifold4O_C_v1.1.hex](Manifold4O_C_v1.1.hex) | [Manifold4O_C_Firmware_Upgrade_Guide.md](Manifold4O_C_Firmware_Upgrade_Guide.md) |

---

不过由于Europi和Ornament & Crime并非为了Manifold固件设计，操作上可能不是那么顺手，因此也不能百分百发挥Manifold固件的所有使用潜力；同时，由于大量diy产品采用的零件以及制造上的标准不一，可能导致在Europi与O_C本身模块上处理的信号存在干扰与波纹。因此如果您需要完美完整体验功能还需前往了解原版Manifold模块合成器。
Since the Europi and Ornament & Crime were not designed for the Manifold firmware, the controls may feel less natural, and the firmware cannot reach its full potential. DIY units also vary in parts and build quality, so the signals handled by the Europi or O_C themselves may pick up noise or ripple. For the complete and most polished experience, please check out the original Manifold module.

## 关于原版Manifold模块
## About the original Manifold module

Manifold的操作逻辑基于12个并列的内部调制模块与对应的参数；您可以自由路由这些内部模块之间的调制关系以及物理输入输出接口；每个内部模块包含三个参数，两个输入，一个输出。
Manifold is built around 12 parallel internal modulation modules, each with its own set of parameters. You can freely patch the modulation between these internal modules as well as to the physical inputs and outputs. Every internal module has three parameters, two inputs, and one output.

<p align="center">
  <img src="Manifold_Structure.png" alt="Manifold原版简介"><br>
  <img src="Manifold_Appearance.png" alt="Manifold原版预览" width="180">
</p>

- [Manifold原版说明书 / Manifold manual](https://environscape.github.io/CodingInspire/support/manual/Manifold_manual.html)

## 关于编码灵感模块化
## About Coding Inspire Modular

以创新技术重塑声音创作的边界，通过精妙的硬件架构和调配机制，赋予模块强大的工作流与多面性。产品皆为灵活的声音工具，既能独立承担核心功能，亦可通过参数组合与模式切换，适配多样化的创作场景。以极简形态承载丰富可能性，借助便捷的连接与多样的方式，即可轻松编织模块网络，让灵感顺畅转化为音乐实验。以技术打破创作枷锁，让模块化回归纯粹的艺术表达。
Coding Inspire Modular pushes the boundaries of sound creation with innovative technology, using refined hardware architecture and modulation systems to give each module a strong workflow and a wide range of capabilities. Every product is a flexible sound tool that can stand alone or be combined through parameter settings and mode switching to fit many creative scenes. With a minimal form factor that carries rich possibilities, you can easily patch up a modular network and turn ideas into musical experiments. Technology breaks the chains of creation, so modular goes back to pure artistic expression.

- [前往官网 / Visit the website](https://environscape.github.io/CodingInspire)
- [淘宝了解 / Browse on Taobao](https://m.tb.cn/h.SQfZFM67ZAOsRs2)
- [Perfect Circuit 完美电路商店 / Perfect Circuit store](https://www.perfectcircuit.com/coding-inspire-modular)

## 联系我们 / Contact us
反馈问题或建议，欢迎邮件联系：
For questions or feedback, please email us:

- [lechenggood@foxmail.com](mailto:lechenggood@foxmail.com)



