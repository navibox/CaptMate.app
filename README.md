<p align="center">
  <img src="docs/play/icon-512.png" width="96" alt="CaptMate icon">
</p>

<h1 align="center">CaptMate</h1>

<p align="center">
  <b>Every metre. Every mile. Every watch.</b><br>
  每一米，每一海里，每一班值守。
</p>

<p align="center">
  <a href="https://captmate.com">Website / 官网</a> ·
  <a href="https://play.google.com/store/apps/details?id=com.captmate.app">Google Play</a> ·
  <a href="https://captmate.com/download/CaptMate-beta.apk">APK</a> ·
  <a href="../../issues">Issues / 问题反馈</a>
</p>

<p align="center">
  <a href="#english">English</a> | <a href="#中文">中文</a>
</p>

<p align="center">
  <img src="docs/screenshots/navi.png" width="260" alt="Navigation mode / 航行模式">
  &nbsp;
  <img src="docs/screenshots/dock.png" width="260" alt="Docking mode / 靠泊模式">
</p>
<p align="center">
  <img src="docs/screenshots/navi_land.png" width="640" alt="Navigation mode, landscape / 航行模式横屏">
</p>
<p align="center"><sub>Screenshots from the built-in demo (simulated data) · 截图来自应用内置演示（模拟数据）</sub></p>

---

## English

CaptMate is a bridge companion app for Android phones and tablets, made by mariners for the watch.
It takes live **NMEA 0183** and **AIS** data from every source on board at once and shows them on layered charts,
with a **docking view** for the last metres alongside and a **navigation view** for the passage.

> ⚠️ **Assistive tool only — not for primary navigation or collision avoidance.**

### Download

| | |
|---|---|
| **Google Play** | [com.captmate.app](https://play.google.com/store/apps/details?id=com.captmate.app) — installs and updates automatically |
| **APK** | [captmate.com](https://captmate.com) — for phones without Google Play; the app tells you when a new version is out |
| **Requires** | Android 7.0 or later, phone or tablet (portrait and landscape) |

Not on a ship yet? Open the app and choose **Try the demo** (Passage or Berthing) — a simulated ship, no equipment needed.

### Main features

**Data sources**
- TCP, UDP, Bluetooth SPP, the phone's own GPS and log replay — several at once.
- **AUTO scan**: join the Pilot Plug or the ship's NMEA Wi-Fi and tap *Scan*; CaptMate tries the common gateways and recommends the best feed.
- Data quality: spike rejection and smoothing, latency compensation, choose the source per value (NMEA, AIS or calculated); true wind is worked out when only relative wind is sent.

**Docking mode (DOCK)**
- ROT bar with optional ROT sound, BOW / AFT sway panel in knots (0.01 kn).
- Motion prediction: hull outlines where the ship will be in 30 s (adjustable), pivot point while turning.
- Berth reference lines and ship-to-ship (STS): distances from bow and stern to the line; distance log along the hull line.

**Navigation mode (NAVI)**
- Routes from GPX, RTZ and CSV, including ECDIS route tables (JRC); rhumb-line and great-circle legs as on ECDIS.
- Route monitor: NEXT / DEST waypoint with DTG, TTG, BRG, XTE, ETA; target ETA → required speed.
- Weather along the route (wind, waves, currents) and an ETA* that includes the forecast currents.
- Arrival and off-track alarms, XTE bar, own track.

**Charts**
- Your own S-57 ENC folders drawn directly (depth areas, soundings, lights, dangers, display categories), MBTiles files and your own tile servers.
- Free online maps for orientation (OpenFreeMap, Open Waters, OpenSeaMap, MapTiler with your own key); download an area for offline use; offline world chart built in.
- User charts: import ECDIS user charts (JRC CSV, ECDIS XML, Transas .aiz) and KML / KMZ / GPX / GeoJSON.

**AIS**
- Every target with vectors, name, MMSI, size, destination and CPA / TCPA; class A / B, AIS aids to navigation, fishing-net buoys.

**Safety & more**
- GPS jamming alarm: warns when the position or speed jumps or the fix is lost, then dead-reckons with a 95 % circle. All alarms gather in one alert circle.
- Anchor watch with a drag alarm that works with the screen off.
- Tides: more than 6,000 stations worldwide, 24-hour curve, chart-datum check.
- Record every NMEA / AIS line and replay at up to 15× speed.
- Night / day / red / green themes, big-figure data panel with sunlight mode, voice readout.
- English and Chinese interface.

### Free and Premium

**Always free:** live data, charts and own ship, AIS, HDG / COG / SOG / ROT, DOCK view, route monitor (ETA, required speed), measure, voice readout, offline world chart.

**Premium:** route alarms and own track, anchor watch, tides, weather and forecast, chart display options, recording and replay, motion prediction, berth lines / STS and your own tile servers.
A free trial unlocks everything; a Premium licence covers up to 3 devices. See [captmate.com](https://captmate.com).

### Report a problem or suggest a feature

Please use **[Issues](../../issues)** — one problem or idea per issue. Search first; if the same thing is already there, add a 👍 or your details to it.

A good bug report has:
1. **App version** (gear › About) and where you installed it from (Google Play or APK).
2. **Phone / tablet model** and Android version.
3. **Data source**: type (TCP / UDP / Bluetooth / phone GPS), the gateway or device (e.g. Pilot Plug, NMEA Wi-Fi brand).
4. **What you did, what you expected, what happened** — step by step.
5. **Screenshot or screen recording**. If it is about data, a short **recording** (gear › Record data, then export the log) helps a lot.
6. Your **position or chart area** if it is a chart problem (you may round it).

> 🔒 Issues are public. **Do not post** licence codes, e-mail addresses, account details or anything private. For licence and payment questions, use the contact options on [captmate.com](https://captmate.com).

---

## 中文

CaptMate 是一款给船舶驾驶员用的 Android 手机 / 平板应用，由海员为值班而做。
它可以同时接入船上所有 **NMEA 0183** 与 **AIS** 数据源，显示在多层海图上；
**靠泊模式**帮你靠好最后几米，**航行模式**陪你走完整个航次。

> ⚠️ **仅作辅助工具，不可作为主要导航或避碰手段。**

### 下载

| | |
|---|---|
| **Google Play** | [com.captmate.app](https://play.google.com/store/apps/details?id=com.captmate.app)：自动安装和更新 |
| **APK** | [captmate.com](https://captmate.com)：适合没有 Google Play 的手机（如国内多数手机），有新版本时应用内会提示 |
| **系统要求** | Android 7.0 及以上，手机或平板（支持竖屏和横屏） |

还没上船？打开应用选择 **试用演示**（航行或靠泊场景），模拟一艘船，不需要任何设备。

### 主要功能

**数据源**
- TCP、UDP、蓝牙 SPP、手机内置 GPS、日志回放，可多个同时接入。
- **一键自动扫描**：连上引航插头或船上的 NMEA Wi-Fi 后点"扫描"，自动尝试常见网关并推荐数据最好的数据源。
- 数据质量：野值剔除与平滑、延迟补偿，每项数据可单独选来源（NMEA、AIS 或计算值）；只有相对风时自动推算真风。

**靠泊模式（DOCK）**
- ROT 条形图与可选 ROT 提示音，BOW / AFT 船首船尾横移面板（单位节，精确到 0.01 节）。
- 运动预测：船体轮廓显示 30 秒（可调）后的船位，转向时标出转心。
- 码头参考线与靠他船（STS）：船首、船尾到岸线的距离；沿船体首尾线的距离计。

**航行模式（NAVI）**
- 支持 GPX、RTZ、CSV 航线，可直接导入 ECDIS（含 JRC）航线表；恒向线和大圆航段按 ECDIS 方式计算。
- 航线监控：下一航路点 / 目的航路点的 DTG、TTG、BRG、XTE、ETA；设定目标 ETA 即给出所需航速。
- 沿途天气（风、浪、流），以及计入预报海流的 ETA*。
- 到达与偏航报警、XTE 偏航条、本船轨迹。

**海图**
- 直接打开自有 S-57 电子海图文件夹（水深区、水深点、灯标、碍航物、显示类别）、MBTiles 文件和自定义瓦片服务器。
- 免费在线地图用于位置参考（OpenFreeMap、Open Waters、OpenSeaMap，MapTiler 需自备密钥）；可下载区域离线使用；内置离线世界海图。
- 用户图：导入 ECDIS 用户图（JRC CSV、ECDIS XML、Transas .aiz）以及 KML / KMZ / GPX / GeoJSON。

**AIS**
- 每个目标的矢量线、船名、MMSI、尺寸、目的港和 CPA / TCPA；区分 A / B 类，显示 AIS 航标和渔网浮标。

**安全及其他**
- GPS 干扰报警：船位或航速跳变、定位丢失时报警，并推算船位、显示 95 % 概率圈；所有报警集中在一个报警圆里。
- 锚位监视，走锚报警，锁屏后台也能工作。
- 潮汐：全球 6000 多个潮汐站，24 小时潮汐曲线，核对海图深度基准。
- 记录全部 NMEA / AIS 语句，最高 15 倍速回放。
- 夜间 / 日间 / 红光 / 绿色主题，数据面板大字与阳光模式，语音播报。
- 中英文界面。

### 免费与 Premium

**永久免费：** 实时数据、海图与本船、AIS、HDG / COG / SOG / ROT、DOCK 靠泊视图、航线监控（ETA、所需航速）、测距、语音播报、离线世界海图。

**Premium：** 航线报警与本船轨迹、锚位监视、潮汐、气象预报、海图显示设置、记录和回放、运动预测、码头岸线 / STS、自定义瓦片服务器。
免费体验可解锁全部功能；Premium 许可证最多 3 台设备。详见 [captmate.com](https://captmate.com)。

### 问题反馈与功能建议

请在 **[Issues](../../issues)** 提交，每个问题或建议单独开一条。提交前先搜索一下；如果已经有人提过，在那条下面点 👍 或补充你的情况即可。

一份好的问题报告包括：
1. **应用版本**（齿轮 › 关于）以及安装来源（Google Play 还是 APK）。
2. **手机 / 平板型号**和 Android 版本。
3. **数据源**：类型（TCP / UDP / 蓝牙 / 手机 GPS），以及网关或设备（如引航插头、NMEA Wi-Fi 品牌）。
4. **操作步骤、预期结果、实际结果**，一步一步写清楚。
5. **截图或录屏**。如果和数据有关，附一段**记录**（齿轮 › 录制数据，然后导出日志）会很有帮助。
6. 如果是海图问题，请写出**位置或海区**（可以取整）。

> 🔒 Issues 是公开的。**请不要贴出**激活码、邮箱、账号信息或其他隐私内容。许可证和付款问题请通过 [captmate.com](https://captmate.com) 上的联系方式联系我们。

---

<p align="center"><sub>© 2026 CaptMate · <a href="https://captmate.com">captmate.com</a></sub></p>
