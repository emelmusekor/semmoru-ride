# 샘모루 별빛 라이더

안양 비산동을 자전거로 달리며 별빛을 모으고 안전 퀴즈를 푸는 3D 게임입니다.

- 주소: https://emelmusekor.github.io/semmoru-ride/
- 대상: 초등 안전

## 파일

| 파일 | 내용 |
|---|---|
| `index.html`, `style.css` | 화면 |
| `game.js` | 3D 게임 |
| `mapdata.js` | 건물과 길 지도 |
| `shops.js` | 가게, 학원, 병원 이름과 위치 |
| `quiz.js` | 동네 퀴즈와 놓을 위치 |
| `tools/build_map.py` | `tools/osm.json`으로 `mapdata.js`를 다시 만드는 프로그램 |

## 고치기

파일을 나누어 불러오는 페이지라서 로컬 서버로 엽니다. 폴더에서 `python -m http.server 8000`을 실행하고 `http://localhost:8000`으로 들어갑니다. 시험할 때는 주소 뒤에 `?go`(바로 시작), `?mode=night`, `?cam=0`, `?view=x,z,각도`, `?auto`를 붙입니다. main 브랜치에 올리면 위 주소에 반영됩니다.

지도 자료 © OpenStreetMap contributors (ODbL)
