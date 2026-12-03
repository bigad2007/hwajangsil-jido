<div align="center">

[English](README.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · **中文**

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=TOILET%20FINDER%20KR&fontSize=46&fontColor=00F5D4&desc=%E5%85%A8%E5%9B%BD%E5%85%AC%E5%8E%95%2029%2C571%20%E6%9D%A1%20%C2%B7%20%E6%8C%89%E8%B7%9D%E7%A6%BB%20%C2%B7%20%E5%B8%A6%E5%AF%BC%E8%88%AA&descAlignY=73&descSize=15&stroke=9B5DE5&strokeWidth=1" alt="TOILET FINDER KR" width="100%" />

# 🚻 韩国公共厕所地图

**从当前位置出发，用地图和步行时间直接找到最近的公共厕所。**

<a href="https://bigad2007.github.io/hwajangsil-jido/"><img src="https://img.shields.io/badge/%E7%AB%8B%E5%8D%B3%E4%BD%BF%E7%94%A8-00F5D4?style=for-the-badge&logo=googlechrome&logoColor=000000" alt="Live demo" /></a>
<img src="https://img.shields.io/badge/HTML-9B5DE5?style=for-the-badge&logo=html5&logoColor=000000" alt="HTML" />
<img src="https://img.shields.io/badge/Leaflet_1.9.4-00F5D4?style=for-the-badge&logo=leaflet&logoColor=000000" alt="Leaflet" />
<img src="https://img.shields.io/badge/%E6%95%B0%E6%8D%AE-29%2C571%E6%9D%A1-9B5DE5?style=for-the-badge&labelColor=000000" alt="29,571 records" />

</div>

---

## ✨ 主要功能

| 功能 | 说明 |
|---|---|
| 📍 基于当前位置搜索 | 获取 GPS 坐标按距离排序，位置变化时用 `watchPosition` 持续更新 |
| 🗺️ 按缩放级别渲染 | 视野大时是点，放大后变成厕所图标，三万条也不卡 |
| 🚨 紧急模式 | 一个按钮弹出最近的厕所，并直接连到路线导航 |
| 🔍 名称与地址搜索 | 输入即时筛选，地图和列表同时更新 |
| 🏷️ 条件筛选 | 24 小时 · 无障碍 · 婴儿 · CCTV · 紧急铃 · 位置已确认 |
| 🧭 路线导航 | 用 OSRM 规划步行、骑行、驾车路线，显示距离、预计时间和转弯提示 |
| ⚠️ 坐标可信度提示 | 公共数据坐标未经验证的条目用橙色和警告文字标出 |

---

## 🧠 工作原理

这是一个没有服务器的**单 HTML 页面**。地图用 Leaflet，数据是同目录下的 `toilets_data.js`（全国 29,571 条），路线来自公开的 OSRM 路由服务。

```mermaid
flowchart TD
    A["加载 index.html"] --> B["初始化 Leaflet<br/>OpenStreetMap 瓦片"]
    B --> C["解析 toilets_data.js<br/>29,571 条 → allData"]
    C --> D{"浏览器定位权限"}
    D -->|"允许"| E["保存当前坐标<br/>启动 watchPosition"]
    D -->|"拒绝/失败"| F["使用默认坐标<br/>首尔市政厅"]
    E --> G["用 haversine 计算全部距离"]
    F --> G
    G --> H["生成 5km 内前 60 条列表"]
    H --> I["应用筛选与排序，渲染面板"]
    G --> J["地图移动/缩放事件"]
    J --> K{"缩放级别"}
    K -->|"15 以上"| L["220 个厕所图标"]
    K -->|"13–14"| M["450 个小图标"]
    K -->|"10–12"| N["600 个点标记（每 3 条取 1）"]
    K -->|"10 以下"| O["2,500 个点标记（每 6 条取 1）"]
    L --> P["点击标记"]
    M --> P
    N --> P
    O --> P
    P --> Q["详情面板<br/>营业时间 · 类型 · 电话 · 步行时间"]
    Q --> R{"选择路线"}
    R -->|"步行/骑行/驾车"| S["调用 OSRM route API"]
    S --> T["路线线 + 分段提示 + 预计时间"]
```

### 设计上在意的地方

1. **三万条绝不一次画完。** `renderByZoom()` 只挑当前视野（`map.getBounds()`）里的条目，并按缩放级别改变数量和标记类型：放大看细节，缩小只看密度。
2. **位置变化时画面不跳。** `openDetail(id, silent)` 里 `silent=true` 时只刷新距离数字，跳过面板动画和地图移动。
3. **数据做了压缩。** 原始公共数据的长字段名缩成 `{i, n, a, la, ln, h, d, b, c, e, t, v, k, tel}`，把文件体积压下来。
4. **步行、骑行时间按标准速度算。** 没有实时路况，所以用实际路线距离 ÷ 标准速度（步行 4km/h、骑行 15km/h）；只有驾车直接用 OSRM 返回的行驶时间。

---

## 🗂️ 目录结构

```text
hwajangsil-jido/
├── index.html          # 界面 + 地图 + 搜索/筛选/详情/路线全部逻辑
├── toilets_data.js     # 全国公共厕所数据 29,571 条（TOILET_DATA）
├── README.md           # 本文档
└── README_hwajangsil.md
```

---

## 🚀 运行

```bash
git clone https://github.com/bigad2007/hwajangsil-jido.git
cd hwajangsil-jido
python3 -m http.server 8080
# 在浏览器打开 http://localhost:8080
```

- 不用安装，也不用构建。一个 `index.html` 加一个数据文件就是全部。
- 直接打开文件也能跑，但定位权限和 OSRM 请求只在 **https 或 localhost** 下稳定。
- 已部署的页面：<https://bigad2007.github.io/hwajangsil-jido/>

---

## ⚠️ 注意事项

- 拒绝定位权限时，会以首尔市政厅的坐标为中心显示周边。
- 公共数据里有些条目的坐标和实际位置有偏差。因此没有 `v` 值的条目会配橙色标记，并提示"坐标精度可能较低"。
- OSRM 的公开服务器是演示用的，响应可能慢，也可能短暂失败。
- 地图瓦片来自 OpenStreetMap，数据出处是行政安全部，各自的使用条款都适用。

---

## 📄 许可与免责

- 著作权归 **Bigad**。禁止未授权复制、再分发和商用。
- 厕所信息是公共数据加工而来，可能与实际运营情况不同，建议出发前确认。

---

<div align="center">

### 🔗 制作者

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b></sub>

</div>
