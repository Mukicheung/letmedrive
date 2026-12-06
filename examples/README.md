# 单键盘网页驱动源码示例（`examples/` & `agent-kit/`）

这里直接公开 **[letmedrive.cn](https://letmedrive.cn)** 线上在用的**单把键盘独立网页驱动源码**与 **AI 自助适配模板套件**（`agent-kit/` 与 `examples/` 采用 [MIT 许可](LICENSE)，零外部依赖，下载到本地双击即可在 Chrome / Edge 打开运行）：

- **[../agent-kit/lmd-driver-template.html](../agent-kit/lmd-driver-template.html)**：`letmedrive.cn` 线上同款「单键盘网页驱动标准模板」（内含 `#lmd-manifest` 硬件门禁与键位声明、`#lmd-protocol` 纯协议钩子、内置模拟固件一键自检与真机 WebHID 读写工作台）。
- **[../agent-kit/AGENT-PROMPT.md](../agent-kit/AGENT-PROMPT.md)**：直接发给 Gemini / Claude / Cursor / ChatGPT 的完整适配提示词与协议规范。把模板、提示词与你手头键盘的官方驱动包丢给 AI，几分钟即可生成一把新键盘的独立网页驱动；测试无误后可在 [letmedrive.cn/?upload=1](https://letmedrive.cn/?upload=1) 一键上传收录。
- **[8bitdo-retro-87.html](8bitdo-retro-87.html)**：基于 `lmd-driver-template.html` 标准三段式架构编写的八位堂 Retro 87 单文件驱动（支持离线点「运行模拟自检」跑通握手与写后读回闭环，或直连真机改键）。
- **[langtu-lt75.html](langtu-lt75.html)**：基于 `lmd-driver-template.html` 编写的狼途 LANGTU LT75（`05AC:024F`）原厂五步 Feature Report 板载调光单文件驱动。
