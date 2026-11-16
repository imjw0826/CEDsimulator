# CEDsimulator (CED Robocon 시뮬레이터)

## 1. 프로젝트 소개

CED Robocon 경기를 브라우저에서 미리 돌려 보는 코트 시뮬레이터입니다. 경기장의 물체를 우리 팀 구역, 상대 팀 구역, 공용 구역 사이로 옮기면서 점수가 어떻게 바뀌는지 확인해 경기 전략을 세우는 것이 목적입니다.

## 2. 기술 스택

- **웹사이트:** HTML, CSS, JavaScript (빌드 과정 없는 정적 사이트)
- **배포:** GitHub Pages

## 3. 이용 방법

**시뮬레이터:** https://imjw0826.github.io/CEDsimulator/simulation.html

- 물체를 끌어서 My Team Area, Open Area, Pit Lane, Opposite Team Area와 각 팀의 Bin으로 옮깁니다.
- 옮길 때마다 양 팀 점수가 자동으로 계산됩니다.
- **Undo Move**로 직전 이동을 되돌리고 **Reset**으로 처음 상태로 돌아갑니다.

https://imjw0826.github.io/CEDsimulator/ 은 소개 페이지이며 상단 메뉴에서 시뮬레이터로 이동할 수 있습니다.

로컬에서 보려면 저장소를 받아 정적 서버로 엽니다.

```bash
git clone https://github.com/imjw0826/CEDsimulator.git
cd CEDsimulator
python3 -m http.server 8000
```

http://localhost:8000/simulation.html 을 엽니다.

## 4. 최근 업데이트

2025-11-19
