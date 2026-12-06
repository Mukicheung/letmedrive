<div align="center">

# Let Me Drive

### 键盘网页驱动 · 插上键盘，直接改键、录宏、调灯光、设磁轴。

免下载安装桌面客户端，在 **macOS** 与 **Windows** 上用 Chrome 或 Edge 打开即连即调。  
已核验支持 **272 个品牌 · 4,953 款机械键盘与磁轴键盘**（含 **441 款磁轴 RT 键盘**）。

**简体中文** · [**English README**](README.en.md) · [**English Web Driver (`letmedrive.cn/en/`)**](https://letmedrive.cn/en/) · [**English Brand Index**](docs/brands.en.md)

[**打开网页驱动**](https://letmedrive.cn) · [**磁轴 RT 专区**](https://letmedrive.cn/hall-effect) · [**Mac 键盘驱动**](https://letmedrive.cn/mac-keyboard-driver) · [**在线键盘测试**](https://letmedrive.cn/keyboard-test) · [**全部 4,953 款型号**](https://letmedrive.cn/keyboards) · [**品牌目录**](docs/brands.md) · [**单键盘开源套件**](agent-kit/) · [**单键盘示例**](examples/)

<br>

<a href="https://letmedrive.cn">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/hero-dark.png">
    <img src=".github/assets/hero-light.png" alt="Let Me Drive 键盘网页驱动主界面" width="100%">
  </picture>
</a>

</div>

---

## 为什么做成一个网页

大多数国产机械键盘与磁轴键盘每换一把就要找安装包、装一套常驻后台的 `.exe` 驱动，Mac 用户甚至连官方客户端都没有。

**[Let Me Drive](https://letmedrive.cn)** 通过浏览器原生 WebHID 接口直接与键盘硬件通信，把两百多个品牌的底层配置协议收敛进同一个干净界面：

- **零安装、零后台常驻**：打开网页连上就调，关掉标签页干干净净，不占系统内存与开机项。
- **Mac 与 Windows 原生通用**：在 Apple Silicon（M1–M4）、Intel Mac、Windows 10/11、Linux、ChromeOS 上体验完全一致（详见 [Mac 键盘驱动说明](https://letmedrive.cn/mac-keyboard-driver)）。
- **板载硬件直写**：改键、Fn 层、宏、灯光与磁轴参数直接写进键盘内置闪存，拔线换电脑、接 iPad 或游戏机照样生效。
- **隐私本地闭环**：所有硬件读写在浏览器本地完成，按键输入绝不上传服务器。

---

## 核心功能

<table>
<tr>
<td width="50%" valign="top">
<h3>多层改键与组合映射</h3>
<p>点选键位即可修改单键、系统快捷键、多媒体控制、鼠标动作或 Fn 层切换；支持一键对调 Mac / Windows 修饰键。</p>
<img src=".github/assets/remap.png" alt="键盘网页驱动在线改键与分层设置" width="100%">
</td>
<td width="50%" valign="top">
<h3><a href="https://letmedrive.cn/hall-effect">磁轴触发行程与 RT 快速触发</a></h3>
<p>已适配 441 款磁轴键盘，单键或全键精细调节触发键程、Rapid Trigger 按下/抬起灵敏度、顶部底部死区校准及 SOCD / DKS / MT / TGL。</p>
<img src=".github/assets/magnetic.png" alt="磁轴键盘网页驱动 RT 快速触发与键程设置" width="100%">
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3>板载宏录制与微秒级编辑</h3>
<p>实时录制按键序列，逐帧增删按下、抬起事件与延时毫秒数，支持一键写入板载宏槽及导出 JSON 备份。</p>
<img src=".github/assets/macro.png" alt="板载键盘宏录制与事件编辑" width="100%">
</td>
<td width="50%" valign="top">
<h3>RGB 灯效、亮度与逐键调色</h3>
<p>切换板载灯效模式、调节流光速度与亮度档位；支持逐键 RGB 的型号可直接在键位图上点选自定义颜色。</p>
<img src=".github/assets/lighting.png" alt="键盘 RGB 背光模式与单键灯光调节" width="100%">
</td>
</tr>
</table>

### [在线键盘测试 · 连击检测与全键无冲](https://letmedrive.cn/keyboard-test)

无需连接 WebHID 授权，打开首页或访问 **[letmedrive.cn/keyboard-test](https://letmedrive.cn/keyboard-test)** 即可直接敲击检测：支持 60% / 65% / 75% / 87 TKL / 104 全尺寸配列切换、实时敲击速度（KPS）、全键无冲（NKRO）同按计数、轴体微动双击连击（Chatter）自动计数与敲击热力图。发现按键连击后可直接连上网页驱动调高板载防抖（Debounce）解决。

<img src=".github/assets/tester.png" alt="在线键盘测试、连击检测与键位热力图" width="100%">

---

## 热门支持品牌直达

目前已核验适配 **272 个品牌、4,953 款型号**。点击下方品牌直达对应网页驱动型号列表，或打开 **[完整品牌与代表型号目录（docs/brands.md）](docs/brands.md)**：

[Keychron（402）](https://letmedrive.cn/brand/keychron) · [Royal Kludge / RK（155）](https://letmedrive.cn/brand/royal-kludge) · [AJAZZ 黑爵（113）](https://letmedrive.cn/brand/ajazz) · [Aula 狼蛛（110）](https://letmedrive.cn/brand/aula) · [Epomaker（102）](https://letmedrive.cn/brand/epomaker) · [Akko（94）](https://letmedrive.cn/brand/akko) · [FL Esports 腹灵（84）](https://letmedrive.cn/brand/fl-esports) · [DARK ALIEN（74）](https://letmedrive.cn/brand/dark-alien) · [Razer 雷蛇（64）](https://letmedrive.cn/brand/razer) · [ATTACK SHARK 攻击鲨（59）](https://letmedrive.cn/brand/attack-shark) · [LANGTU 狼途（58）](https://letmedrive.cn/brand/langtu) · [YUNZII（56）](https://letmedrive.cn/brand/yunzii) · [XINMENG 新盟（54）](https://letmedrive.cn/brand/xinmeng) · [MCHOSE 迈从（53）](https://letmedrive.cn/brand/mchose) · [MonsGeek 魔极客（47）](https://letmedrive.cn/brand/monsgeek) · [Redragon 红龙（47）](https://letmedrive.cn/brand/redragon) · [Dareu 达尔优（44）](https://letmedrive.cn/brand/dareu) · [ASUS 华硕 ROG（42）](https://letmedrive.cn/brand/asus) · [EWEADN 前行者（40）](https://letmedrive.cn/brand/eweadn) · [VGN（40）](https://letmedrive.cn/brand/vgn) · [Keydous（39）](https://letmedrive.cn/brand/keydous) · [HEXGEARS 黑峡谷（37）](https://letmedrive.cn/brand/hexgears) · [MADLIONS 美加狮（35）](https://letmedrive.cn/brand/madlions) · [NuPhy（34）](https://letmedrive.cn/brand/nuphy) · [ATK（33）](https://letmedrive.cn/brand/atk) · [Valkyrie 瓦尔基里（33）](https://letmedrive.cn/brand/valkyrie) · [HELLO GANSS 高斯（31）](https://letmedrive.cn/brand/hello-ganss) · [Logitech 罗技（31）](https://letmedrive.cn/brand/logitech) · [CHERRY 樱桃（30）](https://letmedrive.cn/brand/cherry) · [KZZI 珂芝（30）](https://letmedrive.cn/brand/kzzi) · [Womier（30）](https://letmedrive.cn/brand/womier) · [iRok 艾石头（29）](https://letmedrive.cn/brand/irok) · [IQUNIX 铝厂（26）](https://letmedrive.cn/brand/iqunix) · [Wooting](https://letmedrive.cn/brand/wooting) · [DrunkDeer 醉鹿](https://letmedrive.cn/brand/drunkdeer) · [8BitDo 八位堂](https://letmedrive.cn/brand/8bitdo) · [Dygma](https://letmedrive.cn/brand/dygma) · [LEOBOG](https://letmedrive.cn/brand/leobog)

- 在线总目录检索：[https://letmedrive.cn/keyboards](https://letmedrive.cn/keyboards)
- 大模型与搜索 Agent 结构化索引：[`llms.txt`](https://letmedrive.cn/llms.txt) · [`llms-full.txt`（含全量 USB `VID:PID`）](https://letmedrive.cn/llms-full.txt)

---

## 快速上手

1. 用数据线将键盘连接至电脑（三模键盘请先将机身物理开关拨至 **USB 有线档**；部分型号支持 2.4G 接收器直连）。
2. 使用桌面版 **Chrome** 或 **Edge** 打开 **[letmedrive.cn](https://letmedrive.cn)**（Safari 与 Firefox 未实现 WebHID）。
3. 点击「连接键盘」，在浏览器设备弹窗中选中你的键盘并确认，即可开始改键、录宏、调灯或设置磁轴参数。

遇到弹窗找不到设备或连接排障？请查阅 **[连接与排障指南](docs/guide.zh-CN.md)**。

---

## 常见问题

<details>
<summary><strong>真的不用下载任何键盘驱动软件吗？</strong></summary>

不用。浏览器内置的 WebHID 接口可以直接与键盘配置通道通信，打开 [letmedrive.cn](https://letmedrive.cn) 就能完成改键、宏、灯光与磁轴 RT 设置，关闭页面后没有任何后台进程。
</details>

<details>
<summary><strong>我的国产机械键盘或磁轴键盘官网只有 Windows 驱动，Mac 能用吗？</strong></summary>

能。绝大多数键盘底层的 USB HID 协议与系统无关，在 macOS（M1–M4 及 Intel）上用 Chrome 或 Edge 打开 [Mac 键盘驱动专区](https://letmedrive.cn/mac-keyboard-driver) 连接即可直接修改板载配置。
</details>

<details>
<summary><strong>改完键或调完磁轴 RT 后关掉网页，设置还会保留吗？</strong></summary>

会。配置直接写入键盘硬件板载闪存，断电、关闭浏览器或换插到其他设备后依然保留。
</details>

<details>
<summary><strong>手里的键盘型号还没支持怎么办？</strong></summary>

可以在网页右上角点「提交型号」，在 GitHub 提交[型号适配申请](https://github.com/Mukicheung/letmedrive/issues/new?template=support-request.yml)，或访问 `https://letmedrive.cn/?upload=1` 下载单文件驱动模板与提示词交给 AI 自助生成并上传。
</details>

---

## 单键盘开源适配套件与示例（`agent-kit/` & `examples/`）

仓库直接公开了 `letmedrive.cn` 线上同款的**单把键盘独立网页驱动模板、AI 适配提示词与单文件驱动示例**（`agent-kit/` 与 `examples/` 目录采用 MIT 许可，零外部依赖，下载双击即可在 Chrome / Edge 中运行）：

- **[`agent-kit/lmd-driver-template.html`](agent-kit/lmd-driver-template.html)**：线上同款单键盘网页驱动标准工作台模板（含 `#lmd-manifest` 接口门禁与键位声明、`#lmd-protocol` 纯协议钩子、模拟固件一键自检与真机读写台）
- **[`agent-kit/AGENT-PROMPT.md`](agent-kit/AGENT-PROMPT.md)**：直接发给 Gemini / Claude / Cursor / ChatGPT 的完整单键盘适配提示词（配合官方驱动包即可生成单文件 `.html`，实测通过后可在 [`letmedrive.cn/?upload=1`](https://letmedrive.cn/?upload=1) 上传收录）
- **[`examples/8bitdo-retro-87.html`](examples/8bitdo-retro-87.html)**：基于 `lmd-driver-template.html` 标准架构的八位堂 Retro 87 单文件驱动（内置模拟固件写后读回自检）
- **[`examples/langtu-lt75.html`](examples/langtu-lt75.html)**：基于 `lmd-driver-template.html` 标准架构的狼途 LANGTU LT75（`05AC:024F`）板载五步调光单文件驱动

---

## 反馈与共建

- **反馈连接或功能问题**：页面右下角点击「反馈」，或提交 [GitHub Bug Issue](https://github.com/Mukicheung/letmedrive/issues/new?template=bug.yml)
- **申请新增键盘型号**：[提交适配申请](https://github.com/Mukicheung/letmedrive/issues/new?template=support-request.yml)
- **AI 自助适配与社区贡献**：[上传单文件网页驱动](https://letmedrive.cn/?upload=1) · [特别鸣谢名单](https://letmedrive.cn/thanks) · [文档贡献说明](CONTRIBUTING.md)

由 [Muki Cheung](https://github.com/Mukicheung) 独立设计与维护。本仓库用于产品说明、支持目录检索与问题跟踪；项目与所列键盘厂商无关，各品牌与商标归各自所有者所有。
