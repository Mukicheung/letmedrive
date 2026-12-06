# 连接与排障指南

[返回仓库首页](../README.md) · [已适配品牌目录](brands.md) · [English](guide.en.md)

## 一、三步连接键盘

1. **接入数据线或接收器**：首次配置优先插可传数据的 USB 线，并将键盘背面的三模物理开关拨至 **USB 有线档**（部分型号支持 2.4GHz 接收器无线直连，详见[支持型号总表](https://letmedrive.cn/keyboards)）。
2. **打开网页驱动**：使用电脑端 **Google Chrome** 或 **Microsoft Edge**（89 及以上版本）访问 [letmedrive.cn](https://letmedrive.cn)。
3. **授权通信接口**：点击页面中央的「连接键盘」，在浏览器弹出的 HID 设备列表里选中你的键盘并确认授权，页面会自动识别型号并载入键位图。

手头暂时没接键盘？可以先在[在线键盘测试页](https://letmedrive.cn/keyboard-test)测当前键盘的连击与全键无冲，或在具体型号页点击「先看演示」预览完整调参面板。

---

## 二、板载保存与配置备份

- **硬件板载直写**：在 [Let Me Drive](https://letmedrive.cn) 修改的键位映射、Fn 层、宏、RGB 灯光以及[磁轴 RT 触发行程](https://letmedrive.cn/hall-effect)，均直接写入键盘内置闪存（Onboard Memory）。保存完成后关闭网页不占任何后台内存，拔下换到另一台电脑、iPad 或游戏机依然生效。
- **调参前一键备份**：大范围调整键位或校准磁轴死区前，建议先在面板内点击「导出配置」保存本地 JSON 备份；切勿跨不同型号混用配置文件。

---

## 三、常见连接问题排查

如果点击「连接键盘」后列表为空，或连接后未响应，请按以下顺序逐项核对：

1. **核对浏览器内核**：必须使用桌面版 Chrome、Edge、Brave 或 Opera。苹果自带的 Safari、Firefox 以及手机/平板浏览器未开放 WebHID 接口（Mac 用户请查阅 [Mac 键盘驱动说明](https://letmedrive.cn/mac-keyboard-driver)）。
2. **核对三模档位与线材**：许多三模键盘开关停在 `2.4G` 或 `BT` 蓝牙档时，插 USB 线仅供电而不走有线数据；请拨到有线档，并排除纯充电线或供电不足的扩展坞。
3. **关闭占用通道的官方客户端**：如果后台正开着官方桌面驱动、VIA 客户端或灯效同步软件，它们会独占同一个厂商 HID 配置通道，先退出后台客户端再重连。
4. **Linux 权限配置**：Linux 下若浏览器提示访问被拒，需为对应 USB `VID:PID` 配置 `/etc/udev/rules.d/` 的 `hidraw` 读写权限（`MODE="0660", TAG+="uaccess"`）后重插键盘。

---

## 四、问题反馈与新键盘适配

- **提交新键盘适配**：访问 [letmedrive.cn](https://letmedrive.cn) 右上角点击「提交型号」，或在 GitHub 提交[型号适配申请](https://github.com/Mukicheung/letmedrive/issues/new?template=support-request.yml)。
- **AI 自助生成单文件驱动**：手头有官方安装包或抓包记录的玩家，可在 `https://letmedrive.cn/?upload=1` 下载单文件驱动模板与完整提示词，交给 Claude、Gemini 或 ChatGPT 生成网页驱动并上传共享。
- **反馈连接或功能异常**：请在页面右下角点「反馈」或提交 [GitHub Issue](https://github.com/Mukicheung/letmedrive/issues/new?template=bug.yml)，附上完整型号、操作系统、连接方式（有线 / 2.4G）及浏览器授权弹窗中显示的设备名称。
