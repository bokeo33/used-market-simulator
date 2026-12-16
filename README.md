# 중고거래 시뮬레이터

중고 물품 시세를 검색하고, 나의 마지노선을 정한 뒤, 가상 판매자와 흥정을 연습하는 웹 작품입니다.
링크 하나로 접속 기기에 따라 화면이 나뉩니다. 데스크톱은 시세 노트 + 시뮬레이터(최소 너비 1140px), 폰은 시뮬레이터 전체 화면입니다.

데이터 파일(`data/*.json`)을 불러오기 때문에 `index.html`을 더블클릭해서 열면 상품 목록이 뜨지 않습니다.
이 폴더에서 `python3 -m http.server`를 실행한 뒤 `http://localhost:8000`으로 접속하거나, 웹(GitHub Pages 등)에 올려서 확인하세요.

- `index.html` 시세 노트 + 폰 안 시뮬레이터(iframe)
- `simulator.html` 흥정 시뮬레이터, `data/` 상품·시세·페르소나 JSON
- `thumbnail.mp4` 썸네일 영상 (512x288, 약 10초, 약 0.1MB), `thumbnail.png` 대체 이미지 (720x480)

## 크레딧
- 중고거래 시뮬레이터 © 2026. Hong Jaehyeong All rights reserved. (제작: 홍재형)
- 폰트: Jua — Google Fonts, SIL OFL 1.1
- 상품 사진(`images/*.jpg`): AI로 생성한 이미지
- 마스코트(`images/mascot-*.png`): 서울과학기술대학교 마스코트 '테크뇽' (저작권은 해당 대학에 있음)
- 당근마켓과 무관한 비공식 연습용 작품이며, 상품·판매자는 모두 가상입니다.
