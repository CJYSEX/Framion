<p align="center">
  <img src="assets/framion.png" width="88" height="88" alt="Framion 分层方块图标">
</p>
<h1 align="center">Framion · 帧元</h1>
<p align="center"><strong>为 Minecraft Java 版加入帧生成，保留原有的 OpenGL 渲染方式。</strong></p>
<p align="center">Minecraft 1.21.1 &nbsp; · &nbsp; NeoForge &nbsp; · &nbsp; Windows x64 &nbsp; · &nbsp; 仅客户端</p>
<p align="center">
  <a href="docs/start.md">安装与兼容性</a>　·　<a href="docs/help.md">遇到问题</a>　·　<a href="https://github.com/CJYSEX/Framion/issues/new/choose">中文反馈</a>　·　<a href="docs/privacy.md">隐私说明</a>　·　<a href="docs/en.md">English</a>
</p>

> **首个公测版 Framion 0.9.0 Beta 1（`0.9.0-beta.1`）正在准备中，暂无公开安装包。** 当前文档对应开发版 `0.8.0-beta.25`。公开版本将列在 [Releases](https://github.com/CJYSEX/Framion/releases)。本仓库的 **Code → Download ZIP** 只包含项目资料，不能放进 `mods`。

在大型整合包里转动视角时，即使显卡还有余量，游戏也可能来不及渲染下一帧。Framion 让 Minecraft 继续用 OpenGL 绘制世界，再通过 Direct3D 12 呈现画面，在相邻的游戏帧之间加入 NVIDIA DLSS 生成的中间帧。

**它改善的是画面连续性。** 例如，2× 模式的目标是在两张游戏帧之间补一张画面。游戏并没有因此多处理一次鼠标输入，服务器也不会多运行一次 Tick。Framion 不提供 DLSS 超分辨率。

![帧生成设置：性能方案、NGX 和 Streamline 后端、倍率及模型预设](assets/frame-generation-zh.png)

*开发版中文菜单离线预览。图中展示的是可选设置，不是实机帧率或显卡支持证明。*

## 我的电脑能用吗？

| 检查项 | 当前开发版 |
| --- | --- |
| 游戏 | Minecraft Java 版 **1.21.1**，NeoForge **21.1.82 起、低于 21.2**。不需要服务端安装。 |
| 图形环境 | Windows x64、兼容的 NVIDIA 驱动、Direct3D 12 和 OpenGL 共享纹理支持。 |
| 帧生成 | GeForce RTX 40 系列可从 2× 开始；RTX 50 系列还支持多帧生成。实际可用档位取决于设备、驱动和后端。 |
| 整合包与光影 | 不依赖 ATM10。Sodium、Iris 都是可选项，建议保留整合包原配版本。[查看适配组合](docs/start.md) |

## 第一次使用

已有测试版的玩家可以在世界中按 **F8**，或从 **选项 → Framion** 打开面板。帧生成默认关闭。

1. 开启 **DLSS 帧生成**，选择 **推荐 → NGX → 2×**，插帧模型先留在 **默认**。
2. 点击 **应用**，回到世界，沿同一条路线走一遍并转动视角。不要只在暂停菜单里看帧率。
3. 在 **调试与诊断 → 记录** 打开 **显示帧率**。对照左上角的原始帧和输出帧，同时留意鼠标跟手度与界面清晰度。

| 想调整什么 | 去哪里找 |
| --- | --- |
| 倍率、动态调节、NGX / Streamline | **帧生成**。NGX 支持请求默认或 A/B/C 预设，支持的设备最高可选 6×。切到 Streamline 不会沿用 NGX 预设。 |
| 输入延迟、Reflex、中文输入法 | **延迟与输入**。先试常规 Reflex；增强模式可能增加功耗。 |
| 背包、聊天、文字重影 | **界面与画面**。可尝试将世界与界面分开处理。智能 GUI 为实验功能。 |
| 无边框窗口、DX12 直通 | **显示与 HDR**。自动 HDR 由 Windows 管理。 |

帧生成设置保存在当前实例的 `config/framion/`。Framion 不写入 NVIDIA 全局或应用配置。不同整合包即使共用 Java，只要配置目录独立，模型选择就相互独立。

## 整合包收录

公测版发布后，计划允许**免费、非商业整合包**收录 Framion；**商业用途需另行取得 CJYS Labs 授权**。当前内测包不开放转载。[查看适用范围与第三方组件说明](docs/notices.md)

## 参与反馈

**官方 QQ 交流群：`1138214611`**。在 QQ 中搜索群号即可申请加入，欢迎用中文交流设置、反馈问题或分享公测体验。

如需私下反馈或咨询商业授权，请联系 CJYS Labs：[cjysa@qq.com](mailto:cjysa@qq.com)。

[报告崩溃或画面问题](https://github.com/CJYSEX/Framion/issues/new?template=01-bug.yml) · [反馈卡顿或延迟](https://github.com/CJYSEX/Framion/issues/new?template=02-performance.yml) · [提出建议](https://github.com/CJYSEX/Framion/issues/new?template=03-idea.yml)

可以直接用中文。说明**当时做了什么、看到了什么、用了什么配置**就能开始排查。无需先录日志。GitHub Issues 对所有人可见，请勿直接上传游戏目录、完整日志或含个人信息的截图。[诊断包里有什么？](docs/privacy.md)

---

**CJYS Labs** 独立开发 · 公测阶段闭源。本仓库用于项目说明、版本信息和问题反馈，不包含模组源码或第三方运行库。[署名与第三方说明](docs/notices.md)

**非 Minecraft 官方产品，未经 Mojang 或 Microsoft 批准，与其无关联。** 本项目也不是 NVIDIA 官方产品，未获其背书。
