<div align="center">

[English](README.md) · **한국어** · [日本語](README.ja.md) · [中文](README.zh.md)

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=TOILET%20FINDER%20KR&fontSize=46&fontColor=00F5D4&desc=%EC%A0%84%EA%B5%AD%20%EA%B3%B5%EC%A4%91%ED%99%94%EC%9E%A5%EC%8B%A4%2029%2C571%EA%B0%9C%20%C2%B7%20%EA%B1%B0%EB%A6%AC%EC%88%9C%20%C2%B7%20%EA%B8%B8%EC%B0%BE%EA%B8%B0&descAlignY=73&descSize=15&stroke=9B5DE5&strokeWidth=1" alt="TOILET FINDER KR" width="100%" />

# 🚻 화장실 지도

**내 위치에서 가장 가까운 공중화장실을, 지도와 도보 시간으로 바로 찾습니다.**

<a href="https://bigad2007.github.io/hwajangsil-jido/"><img src="https://img.shields.io/badge/바로_사용하기-00F5D4?style=for-the-badge&logo=googlechrome&logoColor=000000" alt="Live demo" /></a>
<img src="https://img.shields.io/badge/HTML-9B5DE5?style=for-the-badge&logo=html5&logoColor=000000" alt="HTML" />
<img src="https://img.shields.io/badge/Leaflet_1.9.4-00F5D4?style=for-the-badge&logo=leaflet&logoColor=000000" alt="Leaflet" />
<img src="https://img.shields.io/badge/데이터-29,571건-9B5DE5?style=for-the-badge&labelColor=000000" alt="29,571 records" />

</div>

---

## ✨ 핵심 기능

| 기능 | 설명 |
|---|---|
| 📍 내 위치 기반 탐색 | GPS 좌표를 받아 가까운 순서로 정렬, 위치가 바뀌면 `watchPosition`으로 계속 갱신 |
| 🗺️ 줌 단위 렌더링 | 넓게 볼 때는 점, 확대하면 화장실 픽토그램 아이콘으로 바뀌어 3만 건도 버벅이지 않습니다 |
| 🚨 긴급 모드 | 버튼 하나로 가장 가까운 화장실을 띄우고 곧바로 길찾기까지 연결 |
| 🔍 이름·주소 검색 | 입력하는 즉시 필터링, 결과를 지도와 목록에 동시에 반영 |
| 🏷️ 조건 필터 | 24시간 · 장애인 · 유아 · CCTV · 비상벨 · 위치확인됨 |
| 🧭 경로 안내 | OSRM으로 도보 · 자전거 · 자동차 경로, 거리 · 예상 시간 · 회전 안내 단계 표시 |
| ⚠️ 좌표 신뢰도 표시 | 공공데이터 좌표가 검증되지 않은 항목은 주황색과 경고 문구로 구분 |

---

## 🧠 작동 원리

서버가 없는 **단일 HTML 페이지**입니다. 지도는 Leaflet, 데이터는 같은 폴더의 `toilets_data.js`(전국 29,571건), 경로는 OSRM 공개 라우터를 사용합니다.

```mermaid
flowchart TD
    A["index.html 로드"] --> B["Leaflet 지도 초기화<br/>OpenStreetMap 타일"]
    B --> C["toilets_data.js 파싱<br/>29,571건 → allData"]
    C --> D{"브라우저 위치 권한"}
    D -->|"허용"| E["현재 좌표 저장<br/>watchPosition 시작"]
    D -->|"거부/실패"| F["기본 좌표 사용<br/>서울시청"]
    E --> G["haversine 으로 전건 거리 계산"]
    F --> G
    G --> H["5km 이내 상위 60건 목록 생성"]
    H --> I["필터 · 정렬 적용 후 패널 렌더"]
    G --> J["지도 이동/줌 이벤트"]
    J --> K{"줌 레벨"}
    K -->|"15 이상"| L["픽토그램 아이콘 220개"]
    K -->|"13~14"| M["작은 아이콘 450개"]
    K -->|"10~12"| N["점 마커 600개 (3개 중 1개)"]
    K -->|"10 미만"| O["점 마커 2,500개 (6개 중 1개)"]
    L --> P["마커 클릭"]
    M --> P
    N --> P
    O --> P
    P --> Q["상세 패널<br/>운영시간 · 구분 · 전화 · 도보 시간"]
    Q --> R{"길찾기 선택"}
    R -->|"도보/자전거/자동차"| S["OSRM route API 호출"]
    S --> T["경로선 + 단계별 안내 + 예상 시간"]
```

### 설계에서 신경 쓴 부분

1. **3만 건을 한 번에 그리지 않습니다.** `renderByZoom()`이 현재 화면 경계(`map.getBounds()`) 안의 항목만 골라, 줌 레벨에 따라 개수와 마커 종류를 바꿔 그립니다. 확대할수록 자세히, 축소하면 밀도만 보여주는 방식입니다.
2. **위치가 움직여도 화면이 튀지 않습니다.** `openDetail(id, silent)`에서 `silent=true`면 거리 숫자만 갱신하고 패널 애니메이션과 지도 이동을 생략합니다.
3. **데이터를 압축해서 담았습니다.** 원본 공공데이터의 긴 필드명을 `{i, n, a, la, ln, h, d, b, c, e, t, v, k, tel}`로 줄여 파일 크기를 낮췄습니다.
4. **도보·자전거 시간은 표준 속도로 계산합니다.** 실시간 교통정보가 없으므로 실제 경로 거리 ÷ 표준 속도(도보 4km/h, 자전거 15km/h)로 계산하고, 자동차만 OSRM이 계산한 주행 시간을 그대로 사용합니다.

---

## 🗂️ 구조

```text
hwajangsil-jido/
├── index.html          # UI + 지도 + 검색·필터·상세·경로 로직 전체
├── toilets_data.js     # 전국 공중화장실 데이터 29,571건 (TOILET_DATA)
├── README.md           # 이 문서
└── README_hwajangsil.md
```

---

## 🚀 실행

```bash
git clone https://github.com/bigad2007/hwajangsil-jido.git
cd hwajangsil-jido
python3 -m http.server 8080
# 브라우저에서 http://localhost:8080 접속
```

- 설치 과정도, 빌드도 없습니다. `index.html` 하나와 데이터 파일 하나가 전부입니다.
- 파일을 직접 열어도 동작하지만, 위치 권한과 OSRM 요청은 **https 또는 localhost**에서만 안정적으로 동작합니다.
- 이미 배포된 페이지: <https://bigad2007.github.io/hwajangsil-jido/>

---

## ⚠️ 알아둘 점

- 위치 권한을 거부하면 서울시청 좌표를 기준으로 주변을 보여줍니다.
- 공공데이터 특성상 좌표가 실제 위치와 어긋나는 항목이 있습니다. 그래서 `v` 값이 없는 항목은 주황색 마커와 함께 "좌표 정확도가 낮을 수 있다"는 안내를 띄웁니다.
- OSRM 공개 서버는 데모용이라 응답이 느리거나 일시적으로 실패할 수 있습니다.
- 지도 타일은 OpenStreetMap, 데이터 출처는 행정안전부입니다. 각 이용 약관을 따릅니다.

---

## 📄 라이선스 & 면책

- 저작권은 **비가드(Bigad)** 에게 있습니다. 무단 복제·재배포·상업적 사용을 금합니다.
- 화장실 정보는 공공데이터를 가공한 것으로, 실제 운영 여부와 다를 수 있습니다. 방문 전 확인을 권장합니다.

---

<div align="center">

### 🔗 만든 사람

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b> (비가드)</sub>

</div>
