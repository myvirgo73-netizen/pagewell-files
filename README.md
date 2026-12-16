# pagewell-files

Pagewell 앱이 사용자가 누를 때 내려받는 공개 자료입니다. 앱은 파일마다 크기와 SHA-256을 확인합니다.
올린 파일은 바꾸지 말고, 고칠 때는 새 이름으로 추가합니다.

## matgo/ — 꽃놀이 맞고 패 앞면 그림 11벌

- `cards-commons.webp`를 뺀 10벌: Pagewell용으로 만든 그림입니다.
- `cards-commons.webp` (정통 화투):
  - 그림 / Artwork: Spenĉjo, Wikimedia Commons
  - 원본 / Source: https://commons.wikimedia.org/wiki/Category:SVG_Hwatu
  - 라이선스 / License: CC BY-SA 4.0 — https://creativecommons.org/licenses/by-sa/4.0/
  - SVG 48장을 PNG로 그려 크기만 맞춰 한 장에 모았습니다(색·모양 변경 없음). 보너스 패 2장은 Pagewell이 그린 그림입니다. 이 파일은 CC BY-SA 4.0으로 공개합니다.
  - The 48 SVGs were rendered and only scaled to fit one sheet (no change to colour or shape). The two bonus cards are Pagewell's own artwork. This file is shared under CC BY-SA 4.0.

## maps/ — 나라별 지도 (인터넷 없이 보기)

- `maps/catalog.json`: 앱이 읽는 지도 목록입니다. 지도 파일은 [Releases](https://github.com/myvirgo73-netizen/pagewell-files/releases)의 `maps-연도-월`에 있습니다.
- 자료 / Data: © OpenStreetMap contributors — https://www.openstreetmap.org/copyright
- 라이선스 / License: Open Database License (ODbL) 1.0 — https://opendatacommons.org/licenses/odbl/1-0/
- 만든 방법 / How: OpenStreetMap 자료로 만든 [Protomaps](https://protomaps.com) 기본 지도(2026-12-15)에서 나라와 도시 부분만 잘라 필요한 항목만 남긴 PMTiles 파일입니다. 이 파일들도 ODbL 1.0으로 공개합니다.
- These PMTiles files are extracts of the Protomaps basemap build of 2026-12-15, made from OpenStreetMap data, cut to a country or city and reduced to the items the app draws. They are shared under ODbL 1.0.
