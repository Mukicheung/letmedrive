# Let Me Drive · AI 键盘驱动自助适配指南（给你的 AI / Agent 看）

把本文件（或下方提示词）连同 `lmd-driver-template.html` 以及你手上键盘的**官方驱动安装包 / 官方网页驱动源码 / USB 抓包文件**一起发给你的 AI（Gemini、Claude、Cursor、ChatGPT 等），让它直接改出能连真机使用的单文件网页驱动。

测试通过后，打开 `https://letmedrive.cn` 点击顶部「提交型号 · 上传驱动」，把生成的 `.html` 上传即可。我们后台会自动完成安全脱敏、AST 协议提炼与同方案多型号兼容收录。

---

## 直接复制下面这段话发给你的 AI

```text
请帮我把手上这把键盘适配成 Let Me Drive 标准单文件网页驱动（基于我附带的 lmd-driver-template.html）。

【硬性架构与安全红线（违反任一条后台自动拦截）】
1. 只能修改 lmd-driver-template.html 里的前两个标签块：
   - <script id="lmd-manifest" type="application/json">（纯 JSON 元数据、接口门禁、键位图、能力声明）
   - <script id="lmd-protocol" type="text/lmd-protocol">（纯协议编解码模块，唯一导出 export const driverHooks = { ... }）
   严禁修改第三个 <script id="lmd-workbench" type="module"> 测试台代码，严禁新增任何其它 <script> 或外部链接。
2. #lmd-protocol 必须是 100% 纯协议逻辑：
   - 严禁访问任何浏览器全局对象或网络/动态执行 API（禁止出现 window、document、navigator、localStorage、fetch、XMLHttpRequest、WebSocket、Worker、eval、Function、import）。
   - 只允许使用 JS 纯内置对象（Uint8Array、DataView、Array、Object、Math、Number、String、Boolean、Map、Set、Promise、Error、JSON、TextEncoder、TextDecoder）以及参数传入的 (t, ctx)。延时一律调 await ctx.sleep(ms)。
   - 严禁触碰任何固件升级（IAP / Bootloader / Erase Flash）命令；如果知道该型号的 Bootloader PID，必须填进 excludeBootloaderPids。
3. 零编造原则：
   - 每一个 VID/PID、usagePage/usage、reportId、报告字节长度、命令头、校验和算法、键位 slot 编号，都必须来自我提供的官方驱动文件（解包 asar / dll / json / js）或真实 USB HID 抓包，查不到的功能在 caps 里设为 null，绝不猜测硬凑。

【#lmd-manifest 必填规范】
- schemaVersion: 1
- id: 小写连字符唯一标识，如 "monka-3108"
- name: 键盘完整展示名，如 "MONKA 魔咖 3108"
- vendors: 品牌名数组，如 ["MONKA", "魔咖"]
- excludeBootloaderPids: 数组（十六进制字符串，无则填 []）
- identities: 数组（可列出 wired / dongle 2.4G 等连接方式），每项包含：
  - vid / pid: 4 位小写十六进制字符串（如 "0c45"、"8006"）
  - transport: "wired" 或 "dongle"
  - productName: 可选精确 USB 产品名字符串
  - port（强制二级门禁，禁止只认裸 VID/PID）:
    { "usagePage": 65280, "usage": 1, "inReportId": 0, "inBytes": 64, "outReportId": 0, "outBytes": 64, "featureReportId": null, "featureBytes": 0 }
- layout: 键盘键位几何与硬件槽位映射：
  - 每个按键对象的 k 必须使用标准键名：
    esc, f1..f12, grave, 1..0, minus, equal, backspace, tab, q..p, leftbrace, rightbrace, backslash,
    capslock, a..l, semicolon, quote, enter, leftshift, z..m, comma, period, slash, rightshift,
    leftctrl, leftmeta, leftalt, space, rightalt, fn, menu, rightctrl,
    printscreen, scrolllock, pause, ins, home, pageup, del, end, pagedown, up, down, left, right,
    numlock, kpslash, kpasterisk, kpminus, kpplus, kpenter, kp1..kp9, kp0, kpdot
  - 旋钮或自定义扩展键设 "std": null 并提供清晰的 "k" 与 "label"；每个可改键必须带硬件矩阵/索引 "slot"。
- caps: 按真实支持的协议能力填写 remap / lighting / settings（不支持的设为 null 或 []）。

【#lmd-protocol 导出签名规范】
export const driverHooks = {
  // 必填：发只读查询命令核验设备响应（版本/型号/回显），不匹配立即 throw Error 拒绝写入
  async handshake(t, ctx) { return { firmware: '1.0' }; },
  // 改键：返回 { [keyId]: Action }，写入单键 (t, ctx, layer, keyId, action)
  // Action 标准格式：
  //   普通键/修饰组合: { type: 'key', usage: 4, mods: 0 }  (mods bit0..7 = LCtrl,LShift,LAlt,LMeta,RCtrl,RShift,RAlt,RMeta)
  //   多媒体键:       { type: 'consumer', usage: 0xe9 }
  //   鼠标键:         { type: 'mouse', buttons: 1, v: 0, h: 0 }
  //   切层键:         { type: 'layer', op: 'mo' | 'tg', layer: 1 }
  //   禁用/默认/原样保留: { type: 'none' } | { type: 'default' } | { type: 'raw', value: 0x1234, label: '0x1234' }
  async readKeymap(t, ctx, layer) { ... },
  async writeKey(t, ctx, layer, keyId, action) { ... },
  async resetKeymap(t, ctx) { ... },
  // 灯光：{ mode, brightness, speed, color: '#rrggbb', rainbow: boolean }
  async readLighting(t, ctx) { ... },
  async writeLighting(t, ctx, state) { ... },
  // 设置：{ [settingId]: value }
  async readSettings(t, ctx) { ... },
  async writeSetting(t, ctx, id, value) { ... },
  // 必填：模拟固件状态机，让本地打开网页点「运行模拟自检」时 100% 跑通握手与写后读回闭环
  simulate(model, manifest) {
    return {
      info: { vendorId, productId, productName, collections: [...] },
      onOutput(reportId, data, dev) { ... },
      onFeature(reportId, data, dev) { ... },
      getFeature(reportId, dev) { ... },
    };
  },
};

改完后请自查一遍：在浏览器打开该 HTML 点击「运行模拟自检」必须全部通过，然后把完整的单文件 HTML 发给我连真机测试。
```
