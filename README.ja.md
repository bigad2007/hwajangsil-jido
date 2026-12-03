<div align="center">

[English](README.md) · [한국어](README.ko.md) · **日本語** · [中文](README.zh.md)

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=TOILET%20FINDER%20KR&fontSize=46&fontColor=00F5D4&desc=%E5%85%A8%E5%9B%BD%E5%85%AC%E8%A1%86%E3%83%88%E3%82%A4%E3%83%AC29%2C571%E4%BB%B6%20%C2%B7%20%E8%B7%9D%E9%9B%A2%E9%A0%86%20%C2%B7%20%E3%83%AB%E3%83%BC%E3%83%88%E6%A1%88%E5%86%85&descAlignY=73&descSize=15&stroke=9B5DE5&strokeWidth=1" alt="TOILET FINDER KR" width="100%" />

# 🚻 トイレマップ（韓国）

**今いる場所から一番近い公衆トイレを、地図と徒歩時間ですぐ探します。**

<a href="https://bigad2007.github.io/hwajangsil-jido/"><img src="https://img.shields.io/badge/%E3%81%99%E3%81%90%E4%BD%BF%E3%81%86-00F5D4?style=for-the-badge&logo=googlechrome&logoColor=000000" alt="Live demo" /></a>
<img src="https://img.shields.io/badge/HTML-9B5DE5?style=for-the-badge&logo=html5&logoColor=000000" alt="HTML" />
<img src="https://img.shields.io/badge/Leaflet_1.9.4-00F5D4?style=for-the-badge&logo=leaflet&logoColor=000000" alt="Leaflet" />
<img src="https://img.shields.io/badge/%E3%83%87%E3%83%BC%E3%82%BF-29%2C571%E4%BB%B6-9B5DE5?style=for-the-badge&labelColor=000000" alt="29,571 records" />

</div>

---

## ✨ 主な機能

| 機能 | 説明 |
|---|---|
| 📍 現在地からの探索 | GPS 座標を受け取り近い順に並べ、場所が変われば `watchPosition` で更新し続ける |
| 🗺️ ズームに応じた描画 | 広く見るときは点、拡大するとトイレのピクトグラムに変わり、3万件でも重くならない |
| 🚨 緊急モード | ボタン一つで一番近いトイレを出し、そのままルート案内へ |
| 🔍 名前・住所検索 | 入力と同時に絞り込み、結果を地図とリストに同時反映 |
| 🏷️ 条件フィルター | 24時間 · 障碍者用 · 乳幼児 · CCTV · 非常ベル · 位置確認済み |
| 🧭 ルート案内 | OSRM で徒歩・自転車・自動車の経路、距離・予想時間・曲がり角の案内 |
| ⚠️ 座標の信頼度表示 | 公共データの座標が未検証の項目はオレンジと警告文で区別 |

---

## 🧠 仕組み

サーバーのない**単一 HTML ページ**です。地図は Leaflet、データは同じフォルダの `toilets_data.js`（全国29,571件）、ルートは公開 OSRM ルーターを使います。

```mermaid
flowchart TD
    A["index.html 読み込み"] --> B["Leaflet 初期化<br/>OpenStreetMap タイル"]
    B --> C["toilets_data.js を解析<br/>29,571件 → allData"]
    C --> D{"ブラウザの位置権限"}
    D -->|"許可"| E["現在座標を保存<br/>watchPosition 開始"]
    D -->|"拒否/失敗"| F["既定の座標を使用<br/>ソウル市庁"]
    E --> G["haversine で全件の距離を計算"]
    F --> G
    G --> H["5km 以内の上位60件リストを作成"]
    H --> I["フィルター・並び替えを適用してパネル描画"]
    G --> J["地図の移動/ズームイベント"]
    J --> K{"ズームレベル"}
    K -->|"15以上"| L["ピクトグラムアイコン220個"]
    K -->|"13〜14"| M["小アイコン450個"]
    K -->|"10〜12"| N["点マーカー600個（3件に1件）"]
    K -->|"10未満"| O["点マーカー2,500個（6件に1件）"]
    L --> P["マーカーをクリック"]
    M --> P
    N --> P
    O --> P
    P --> Q["詳細パネル<br/>営業時間・区分・電話・徒歩時間"]
    Q --> R{"ルートを選ぶ"}
    R -->|"徒歩/自転車/自動車"| S["OSRM route API 呼び出し"]
    S --> T["経路線＋区間案内＋予想時間"]
```

### 設計で気をつけたところ

1. **3万件を一度に描きません。** `renderByZoom()` が現在の表示範囲（`map.getBounds()`）内の項目だけを選び、ズームレベルに応じて件数とマーカーの種類を変えます。拡大すれば詳しく、縮小すれば密度だけを見せる方式です。
2. **位置が動いても画面が飛びません。** `openDetail(id, silent)` で `silent=true` なら距離の数字だけ更新し、パネルのアニメーションと地図移動を省きます。
3. **データを圧縮して入れています。** 元の公共データの長いフィールド名を `{i, n, a, la, ln, h, d, b, c, e, t, v, k, tel}` に短縮し、ファイルサイズを抑えました。
4. **徒歩・自転車の時間は標準速度で計算します。** リアルタイム交通情報がないので、実際の経路距離 ÷ 標準速度（徒歩4km/h、自転車15km/h）で計算し、自動車だけ OSRM が返す所要時間をそのまま使います。

---

## 🗂️ 構成

```text
hwajangsil-jido/
├── index.html          # UI + 地図 + 検索・フィルター・詳細・ルートのロジック全体
├── toilets_data.js     # 全国の公衆トイレ29,571件（TOILET_DATA）
├── README.md           # この文書
└── README_hwajangsil.md
```

---

## 🚀 実行

```bash
git clone https://github.com/bigad2007/hwajangsil-jido.git
cd hwajangsil-jido
python3 -m http.server 8080
# ブラウザで http://localhost:8080 を開く
```

- インストールもビルドもありません。`index.html` とデータファイル、それだけです。
- ファイルを直接開いても動きますが、位置権限と OSRM リクエストは **https か localhost** でだけ安定します。
- 公開済みページ: <https://bigad2007.github.io/hwajangsil-jido/>

---

## ⚠️ 注意点

- 位置権限を拒否すると、ソウル市庁の座標を基準に周辺を表示します。
- 公共データの性質上、座標が実際の位置とずれている項目があります。そのため `v` の値がない項目はオレンジのマーカーと「座標の正確度が低い場合があります」という案内を出します。
- OSRM の公開サーバーはデモ用なので、応答が遅かったり一時的に失敗したりします。
- 地図タイルは OpenStreetMap、データの出所は行政安全部です。それぞれの利用規約に従います。

---

## 📄 ライセンス・免責

- 著作権は **Bigad** にあります。無断複製・再配布・商用利用を禁じます。
- トイレ情報は公共データを加工したもので、実際の運営状況と異なることがあります。訪れる前の確認をおすすめします。

---

<div align="center">

### 🔗 作った人

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b></sub>

</div>
