# Connection & Troubleshooting Guide

[Back to README](../README.en.md) · [Supported Brands Directory](brands.en.md) · [简体中文](guide.zh-CN.md)

## 1. Connect in Three Steps

1. **Plug in your keyboard**: Start with a data-capable USB cable and set your keyboard's physical mode switch to **USB Wired** (selected 2.4 GHz receivers are also supported — check the [full compatibility list](https://letmedrive.cn/en/keyboards)).
2. **Open the web driver**: Visit [letmedrive.cn/en](https://letmedrive.cn/en/) in desktop **Google Chrome** or **Microsoft Edge** (v89+).
3. **Authorize WebHID**: Click **Connect Keyboard**, pick your device in the browser's HID chooser dialog, and confirm. Let Me Drive automatically identifies your model and loads its layout.

Want to test key chatter or N-key rollover without connecting WebHID? Open the [Online Keyboard Tester](https://letmedrive.cn/en/keyboard-test) directly.

---

## 2. Onboard Memory & Backups

- **Direct onboard persistence**: Key remaps, layers, macros, RGB lighting, and [Hall-effect Rapid Trigger / actuation settings](https://letmedrive.cn/en/hall-effect) are written directly to the keyboard's onboard flash memory. Close the tab when finished — zero background daemons remain running, and your settings travel with the keyboard across Windows, macOS, Linux, and consoles.
- **Profile backups**: Before recalibrating Hall-effect switches or overhauling keymaps, export a JSON backup from the configurator. Only import profiles exported from the exact same keyboard model.

---

## 3. Troubleshooting Checklist

If your keyboard does not appear in the browser chooser or fails to respond:

1. **Browser check**: Use desktop Chrome, Edge, Brave, or Opera. Safari, Firefox, and mobile browsers do not implement WebHID (see [macOS Keyboard Driver Guide](https://letmedrive.cn/en/mac-keyboard-driver)).
2. **Tri-mode switch & cable**: On tri-mode keyboards left in `2.4G` or `BT` mode, plugging in a USB cable often charges the battery without exposing the wired USB interface. Flip the switch to Wired mode and connect directly to a host USB port.
3. **Close competing vendor software**: Official desktop drivers, VIA desktop apps, or RGB sync utilities can lock the vendor HID interface. Quit them completely and reconnect.
4. **Linux `hidraw` permissions**: On Linux, grant user access to `/dev/hidraw*` via a udev rule (`MODE="0660", TAG+="uaccess"`) and replug the keyboard.

---

## 4. Reporting Bugs & Adding Keyboards

- **Request a new model**: Click **Submit Model** at [letmedrive.cn/en](https://letmedrive.cn/en/) or open a [Support Request Issue](https://github.com/Mukicheung/letmedrive/issues/new?template=support-request-en.yml).
- **Build with AI**: Download the single-file HTML driver template and prompt contract at `https://letmedrive.cn/en/?upload=1` to generate and contribute a driver using Claude, Gemini, or ChatGPT.
- **Report a bug**: Use the in-app **Feedback** button or open a [Bug Report](https://github.com/Mukicheung/letmedrive/issues/new?template=bug-en.yml) with your exact model name, OS, connection mode (wired / 2.4G), and browser version.
