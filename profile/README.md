# PWADesk

Open-source tools for putting a website on the phone's home screen as a PWA: install pages, install-rate measurement, notifications.

"Desk" as in desktop: the home screen is where we want your site to live.

## Projects

- [install-page](https://github.com/pwadesk/install-page): generate an install page for your site with one command. One-tap install on Android, a jump out of Facebook and TikTok's in-app browsers into Chrome, an iPhone guide, and install-rate events by ad source. Static files, no backend.

## How to use

**Do it yourself.** Generate an install page with one command, then upload the folder to your own server:

```bash
npx github:pwadesk/install-page \
  --name "Demo Shop" \
  --url https://example.com/install/ \
  --target https://example.com/ \
  --icon-192 icon-192.png --icon-512 icon-512.png \
  --out install
```

You need Node.js 18.3 or later and two square PNG icons, 192×192 and 512×512. Every option, the events the page reports and its limits are in the [install-page README](https://github.com/pwadesk/install-page#readme).

**Have us run it.** Notifications and install statistics need a server, so we run them as a hosted service at [pwa.aitap.vip](https://pwa.aitap.vip/). You send the materials and test it. We do the rest.

1. **Send materials.** Website address, icon, name, description and a few screenshots.
2. **We check and build.** We check that your site can be installed, then build the install page and connect notifications.
3. **Test on your phone.** Follow a checklist on your own phone: install it and receive a notification.
4. **Start using it.** Put the install page in your ads, texts, group chats or shop QR codes.

## What we do not build

- Pages that imitate Google Play or the App Store
- Fake ratings, reviews or download counts
- Cloaking, or anything else meant to hide a page from ad review

---

PWADesk 做的是把网站装到手机桌面的开源工具：安装页、装机率统计、通知。不做仿应用商店的页面，不做假评分和假评论，不做躲广告审核的东西。

## 怎么用

**自己动手**：一条命令生成安装页，把生成的文件夹传到自己的服务器。命令和全部参数见 [install-page 的中文说明](https://github.com/pwadesk/install-page/blob/main/README.zh-CN.md)。

**交给我们**：通知和安装统计需要服务器，由我们托管，在 [pwa.aitap.vip](https://pwa.aitap.vip/)。你准备资料和验收，其余我们来做。

1. **提交资料**：网站地址、图标、名称、介绍和几张截图。
2. **检查和制作**：我们先查网站能不能装，再做好安装页、接好通知。
3. **手机上验收**：你用自己的手机，对着清单装一遍、收一条通知。
4. **开始使用**：把安装页放进广告、短信、社群或门店二维码。
