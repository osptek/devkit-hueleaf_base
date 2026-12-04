<div align="center">

# 🍃 HueLeaf

**3.7" Color E-Ink Kit · User Manual**

Firmware (ESP32-C5) + WeChat Mini Program "**鱼鹰开源**" (Osprey Open Source)

📱 Search for the mini program **"鱼鹰开源"** in WeChat to get started

[简体中文](README.md) | **English**

</div>

---

## 📖 Contents

| | | |
| --- | --- | --- |
| [① Overview](#-overview) | [② Before You Start](#-before-you-start) | [③ Quick Start](#-quick-start-5-steps) |
| [④ Mini Program Guide](#-mini-program-guide) | [⑤ Buttons on the Device](#-buttons-on-the-device) | [⑥ Choosing a Color Format](#-choosing-a-color-format) |
| [⑦ Troubleshooting](#-troubleshooting) | [⑧ Usage Notes](#-usage-notes) | [⑨ Specs & Limits](#-specs--limits) |

> [!TIP]
> 🎬 **Tutorial video**: [video/hueleaf_base_demo_tutorial.mp4](video/hueleaf_base_demo_tutorial.mp4) (about 3 min, silent, portrait)

> [!NOTE]
> This manual describes the current software and firmware as built. Items marked with ⚠ need special attention.

---

## 🌿 Overview

HueLeaf is a **3.7-inch, 480×720 portrait** color e-ink display. With the WeChat mini program "鱼鹰开源", you can send photos and pictures from your phone to the screen.

**✨ Main features**

| Feature | Description |
| --- | --- |
| 🖼 Send images from your phone | Pick from the album or take a photo; crop and zoom to frame it |
| 🎨 Three color formats | 6-Color / True Color / Full Color — pick what suits you |
| 💾 Save to the device | Keep the images you like on the device's SD card and bring them back any time |
| 📚 Device gallery | Connect a different phone to the same device and see the same images on the SD card |
| 🔁 Looping playback | Drag images into the "Playlist box" and step through them with buttons or the power key |
| 🔋 Very low power | The e-ink image stays on the screen even without power |

---

## 🧰 Before You Start

### What you need

| Item | Notes |
| --- | --- |
| HueLeaf kit | The board with the 3.7" e-ink screen, powered by battery or USB |
| Phone | WeChat installed, able to open the mini program "鱼鹰开源", **Bluetooth on**, WeChat allowed to use Bluetooth / location |
| WiFi | Your home router |
| TF card (optional) | For saving images and the gallery. **Must be FAT32.** Insert it into the board's TF slot |

> [!WARNING]
> **⚠ Your phone and the kit must be on the same WiFi!**
>
> - Sending images and browsing the gallery work over the local network, so the phone and the device must be on the **same router's** WiFi.
> - If the phone is on mobile data or a different WiFi, it cannot find the device and sending will fail.
> - If you set up the device on network A, the phone must be on network A afterwards too.

### 💳 About the TF card

- It must be **FAT32**. If it is exFAT / NTFS, the device will report that no SD card was detected; format it as FAT32 on a computer.
- You can **insert it later** without restarting the device.
- Without a TF card you can still send images, but you cannot save them, and there is no gallery or looping playback.

---

## 🚀 Quick Start (5 steps)

```text
①  Power on the kit
②  Open the mini program "鱼鹰开源" → "HueLeaf" page → tap "Select device" (top right) → choose HueLeaf-XXXX
③  In the "WiFi setup" card, set up your home WiFi and wait until the device shows it is online
④  Make sure the phone is on the same WiFi → open "Send image" → pick, crop, choose a color format, generate the preview, send
⑤  If you like it, tap "Satisfied? Save to device"; later you can bring it back from the "Device gallery"
```

---

## 📱 Mini Program Guide

> The mini program is in Chinese. Chinese button names are shown in quotes after the English description, so you can match them on screen.

### 4.1 Connect to the device (Bluetooth)

1. Open the "彩叶HueLeaf" home page. The device status card is at the top.
2. Tap **"选择设备" (Select device)** at the top right of the card (it reads "切换设备" / Switch device when already connected).
3. The bottom panel lists nearby devices named `HueLeaf-XXXX` (XXXX is the last digits of the device ID). If several are nearby, pick by the ID.
4. After you tap, the status shows "连接中" (connecting), then **"在线" (online)**.
5. The card shows:
   - **WiFi**: the device's current network status and signal strength
   - **Battery**: percentage; "⚡ 充电中" (charging) appears while charging
6. To disconnect, tap "断开连接" (Disconnect) at the bottom of the card.

<details>
<summary>🔎 Can't find the device?</summary>

- Make sure Bluetooth is on and WeChat has Bluetooth permission.
- Move the device close to the phone.
- While the device is connecting to WiFi it pauses Bluetooth advertising; it resumes automatically once the result is known.

</details>

### 4.2 Set up WiFi on the device

Use the **"WiFi 配网" (WiFi setup)** card on the home page.

> [!WARNING]
> The card shows a red notice: **the phone and the kit must be on the same WiFi.** After setup, connect your phone to this same WiFi.

1. Finish the Bluetooth connection first (status shows "online").
2. Tap **"设置 WiFi" (Set WiFi)** (it reads "更换 WiFi" / Change WiFi if already set).
3. In the bottom panel:
   - If your phone is on WiFi, "使用手机当前网络" (Use the phone's current network) appears — tap it to fill in the name.
   - Or pick a network from the history list.
   - Or type the WiFi name and password manually.
4. After you confirm, a three-step progress appears: **Send → Device connecting → Connected**.
5. On success the device IP is shown and the status becomes online.

The device remembers this network and **reconnects automatically on the next boot**.

<details>
<summary>🔎 WiFi setup failed?</summary>

- Check the password (usually at least 8 characters).
- Keep the router close to the device.
- It cannot be a public WiFi that needs a web login (hotels, malls).
- Tap retry on the card, or try a different network.

</details>

### 4.3 Send an image

The "刷图" (Send image) entry on the home page is only tappable once the device is online (it is greyed out otherwise). On the page there are three steps:

#### Step 1　Choose a picture

1. Tap "点击选择图片" (Tap to choose a picture) and pick from the album or take a photo.
2. In the crop screen:
   - **Drag with one finger** to move the picture
   - **Pinch with two fingers** to zoom
   - The frame is 480×720 portrait; white areas are uploaded as margin
   - "重置" (Reset) returns to the initial framing
3. Tap **"确认裁剪" (Confirm crop)**. You can later use "重新选图" (Choose again) or "重新裁剪" (Crop again).

#### Step 2　Choose colors

1. Under "颜色格式" (Color format), choose **6色 / 真彩 / 全彩** (6-Color / True Color / Full Color). See [Choosing a color format](#-choosing-a-color-format).
2. Tap **"生成预览" (Generate preview)**. When the progress bar finishes, an e-ink preview is shown.

> More colors take longer to process. Please wait and do not leave the page.

#### Step 3　Preview and send

1. Tap the preview to zoom in. The preview simulates the e-ink colors and will differ slightly from your phone screen.
2. Tap **"发送到设备" (Send to device)**:
   - The button shows a percentage and the preview shows a scanning animation
   - Tap the button again during upload to cancel
3. After the upload the device refreshes the screen, which takes **ten to a few dozen seconds**. The e-ink screen flashes a few times — this is normal.
4. When done, the preview shows "已显示到墨水屏" (Shown on the e-ink screen).

> [!CAUTION]
> During the screen refresh, do not disconnect the phone, leave the page, or switch the device off.

### 4.4 Save an image to the device (SD card)

After an image is shown, a button **"满意？存储到设备" (Satisfied? Save to device)** appears.

1. Tap the button.
2. In the dialog you can rename the image; the default is the current date and time (e.g. "12月4日 15:30").
3. After you confirm, the device copies the image to the SD card and your phone creates a small thumbnail that is saved along with it.
4. On success the button changes to "已存到设备 ✓" (Saved to device).

**Notes**

- What is saved is **the image currently on the screen**. After you send a new image, the previous one can no longer be saved.
- The same image cannot be saved twice ("这张图已经存过了" / Already saved).
- If the SD card is full or has reached 200 images, saving fails.
- With no SD card inserted: "设备没有检测到 SD 卡" (No SD card detected).
- Saving is **not automatic** — it only happens when you tap the button.

### 4.5 Device gallery

Open **"设备图库" (Device gallery)** from the home page. Everything in the gallery (images, thumbnails, names) is stored on the device's SD card, so **any phone connected to the same device sees the same gallery**.

Before opening it: the device must be online and the phone on the same WiFi.

**Page layout**

| Area | Content |
| --- | --- |
| Top | Title, number of images, free space on the SD card |
| Middle | The "Playlist box" (see 4.6) |
| Below | Image grid: thumbnail, name, time, size, format tag (6色 / 真彩 / 全彩) |

- The image currently on the screen has a "**正在显示**" (Now showing) tag at the bottom-left of its thumbnail.
- Thumbnails are fetched from the device the first time (slowly) and then cached on the phone.
- **Pull down** to refresh the gallery.

**Tap an image to open its menu**

| Option | What it does |
| --- | --- |
| 显示到墨水屏 (Show on e-ink) | Makes the device show this image (ten to a few dozen seconds) |
| 加入播放框 / 移出播放框 (Add to / Remove from Playlist box) | Add or remove it from the loop |
| 删除这张图 (Delete this image) | Permanently deletes it from the SD card, with a confirmation. **It cannot be undone** |

> [!IMPORTANT]
> The device serves only **one** connection at a time. The gallery page holds the connection while it is open and releases it when you leave. Do not operate the same device from two phones at once.

### 4.6 Playlist box and looping

The Playlist box at the top of the gallery decides **which images loop and in what order**.

| To do this | Do this |
| --- | --- |
| **Add to the box** | Long-press an image in the gallery; its thumbnail follows your finger. Drag it into the dashed box at the top and release; it is inserted where you let go. You can also tap an image and choose "Add to Playlist box" |
| **Reorder** | Long-press an image in the box and drag it left or right, then release. The order in the box, **left to right**, is the playback order, shown by the number at the top-left |
| **Remove from the box** | Drag the image out of the box and release, or tap it and choose "Remove from Playlist box". The image itself stays in the gallery |
| **Turn looping off** | Leave the box **empty** |

**Switching images**

- The bottom of the gallery has **"‹ 上一张" (Previous) and "下一张 ›" (Next)**. They step through the box in order and wrap around after the last image.
- The image **currently showing** in the box has a thick black frame, a green outer ring and a "正在显示" (Now showing) label.
- If the image on screen is not in the box: "Next" shows the first image and "Previous" shows the last.
- When the box is empty the buttons are greyed out and tapping them tells you to drag images into the box first.

**Automatic saving**

- Every drag, add or remove is synced to the device automatically; the top-right of the box shows "同步中…" (Syncing) and "已同步到设备" (Synced). There is no save button.
- The playlist is stored on the device's SD card — there is only one, and other phones see it too.
- If you delete an image in the box from the gallery, it is removed from the box and the numbers close up automatically.

---

## 🔘 Buttons on the Device

| Key | Action | Result |
| --- | --- | --- |
| **Power key** | Short press | Switches to the **next image** in the playlist order and refreshes the screen |
| **Power key** | Long press | Powers the device off (hardware function of the power chip) |

**For a short press to switch images:**

1. A TF card is inserted and contains images.
2. The Playlist box has at least one image (with an empty box the key does nothing).
3. The device has connected to WiFi since boot.
4. After a power cycle, a phone must have connected at least once to give the device the display waveform; the device remembers it, so later restarts no longer need the phone.
5. While a phone is sending or the device is refreshing, presses are ignored; repeated presses during a refresh are dropped, so it will not skip several images in a row.

> 💡 If the key does nothing, connect a serial console and look for log lines starting with `key_next`: at startup it prints `power key = next image`, and on each press it prints the result or the reason.

---

## 🎨 Choosing a Color Format

| Format | Characteristics | Best for |
| --- | --- | --- |
| **6-Color** (6色) | The 6 native e-ink colors; best compatibility | Illustrations, posters |
| **True Color** (真彩) | Refreshes twice; richer color than 6-Color, smaller data than Full Color | Everyday photos — a balance of data size and quality |
| **Full Color** (全彩) | **Best** color fidelity, largest data (about 507 KB) | Landscapes and portraits where color matters most |

> 💡 Try 6-Color or True Color first; switch to Full Color if you want the best result.

---

## 🛠 Troubleshooting

<details>
<summary><b>Q1　Can't find the device / Bluetooth won't connect</b></summary>

- Check phone Bluetooth and WeChat's Bluetooth / location permission.
- Move the device close to the phone and restart it.
- While the device is connecting to WiFi it pauses advertising; wait a moment and search again.

</details>

<details>
<summary><b>Q2　WiFi setup fails</b></summary>

- A wrong password, a router that is too far away, or a public login WiFi will all fail.
- If your router only has 5 GHz or only 2.4 GHz enabled, confirm the device supports it.
- Tap retry, or try another network.

</details>

<details>
<summary><b>Q3　"Send image" is greyed out and says the device is not on WiFi</b></summary>

- Finish WiFi setup first and wait until the home page shows the device online.

</details>

<details>
<summary><b>Q4　I can open the send page, but sending fails / the device can't be found</b></summary>

- ⚠ **The most common cause: the phone and the kit are not on the same WiFi.** Connect the phone to the same network as the kit and turn off "WiFi assist / auto-switch to mobile data".
- If the router has "AP isolation" or a "guest network" enabled, devices on the same network cannot reach each other — turn it off.

</details>

<details>
<summary><b>Q5　Sending stopped halfway</b></summary>

- Tap "Send to device" again; it uploads from the start.
- The device serves one connection at a time, so do not use another phone at the same time.

</details>

<details>
<summary><b>Q6　"设备没有收到驱动波形，请重试" (The device did not receive the drive waveform)</b></summary>

- Just retry. The mini program sends the waveform at the start of every connection.

</details>

<details>
<summary><b>Q7　"设备正在忙，请稍后再试" (The device is busy)</b></summary>

- The device may still be refreshing or handling the previous upload. Wait a moment and try again.

</details>

<details>
<summary><b>Q8　Gallery says "设备没有检测到 SD 卡" (No SD card detected)</b></summary>

- Make sure the TF card is inserted properly and is FAT32.
- Re-insert the card, then pull down to refresh the gallery.

</details>

<details>
<summary><b>Q9　Saving fails: "SD 卡空间不足或图片已满" (SD card full)</b></summary>

- Delete some images you no longer need, or use a larger card (up to 200 images).

</details>

<details>
<summary><b>Q10　Saving fails: "设备里没有可保存的图片，请先发送一张" (Nothing to save — send an image first)</b></summary>

- What is saved is the image currently on the screen. If you just sent a new image that did not finish, or the device was restarted, there is nothing to save. Send it again, then tap save.

</details>

<details>
<summary><b>Q11　Thumbnails stay on "加载中" (Loading)</b></summary>

- Thumbnails are fetched one by one in the background; with many images it takes a while.
- If they still don't appear after a long time, pull down to refresh the gallery.

</details>

<details>
<summary><b>Q12　I can't drag in the Playlist box</b></summary>

- You need to **long-press** briefly before dragging starts; move your finger once the thumbnail follows it.
- You can also tap an image and use "Add to Playlist box" from the menu instead.

</details>

<details>
<summary><b>Q13　The power key does nothing</b></summary>

- Check whether the Playlist box is empty, whether the card has images, and whether the device is online.
- Presses are ignored during a screen refresh.
- Connect a serial console and check the `key_next` log lines.

</details>

<details>
<summary><b>Q14　Ghosting or color differences on the screen</b></summary>

- This is a characteristic of e-ink; refreshing a few more times helps. The preview colors also differ slightly from the real screen.

</details>

---

## ⚠ Usage Notes

- **The phone and the kit must be on the same WiFi** to send images and browse the gallery.
- During a screen refresh (ten to a few dozen seconds), do not cut power, remove the TF card, or leave the mini program page.
- Do not remove the card while the SD card is being read or written (saving, deleting, switching); files could be damaged.
- The e-ink image stays after power-off; it is still a good idea to change the image now and then to protect the screen.
- Avoid high temperature, humidity and long exposure to strong sunlight.
- The device serves only one phone at a time; take turns when several people use it.
- The drive waveform data used by the mini program is restricted material. Do not share the mini program source or that data.

---

## 📋 Specs & Limits

| Item | Details |
| --- | --- |
| Screen | 3.7" color e-ink, 480×720 portrait |
| MCU | ESP32-C5 (Bluetooth + WiFi) |
| Bluetooth name | `HueLeaf-XXXX` |
| Communication | Bluetooth for WiFi setup, WiFi (LAN) for sending images |
| Mini program | WeChat mini program "鱼鹰开源" |
| Color formats | 6-Color / True Color / Full Color |
| Full Color size per image | about 507 KB |
| Max images in the gallery | 200 |
| Image name length | up to 64 bytes (about 21 Chinese characters) |
| Thumbnail | 96×144, created by the phone, max 24 KB |
| TF card format | FAT32 |
| Playlist box | One only; plays in order and loops; empty = no looping |
| Gallery connections | 1 phone at a time |
| Power key short press | Next image in the Playlist box |
| Power key long press | Power off |

---

<div align="center">

🍃 **HueLeaf** · 鱼鹰开源

</div>
