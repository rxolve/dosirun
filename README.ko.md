# 도시런

미니어처 도시에서 즐기는 추격 게임입니다. 서울, 런던, 뉴욕을 건물 하나하나까지 디오라마로 만들었고, 각 도시의 공공 열차 정보에 따라 열차가 지도 위를 달립니다. 달리거나 열차를 타고 명소를 찾아가 스탬프를 모으고, 추격자를 피하세요.

**https://dosirun.select1.app** ([런던](https://dosirun.select1.app/london), [뉴욕](https://dosirun.select1.app/nyc))

[English](README.md)

<a href="https://dosirun.select1.app"><img src="docs/seoul.jpg" width="98.6%" alt="서울 도심 미니어처 지도의 거리를 달리는 플레이어와 근처의 추격자 둘, 스탬프 13개 중 6개와 추격자 3명을 표시하는 LED 안내판"></a><br>
<a href="https://dosirun.select1.app/london"><img src="docs/london.jpg" width="49%" alt="런던 미니어처 지도에서 더 샤드와 템스강 옆 거리를 달리는 플레이어와 근처의 추격자 둘, 스탬프 13개 중 6개와 추격자 3명을 표시하는 LED 안내판"></a>
<a href="https://dosirun.select1.app/nyc"><img src="docs/nyc.jpg" width="49%" alt="미드타운 맨해튼 미니어처 지도에서 엠파이어 스테이트 빌딩으로 향하는 플레이어와 타임스 스퀘어 근처의 추격자, 스탬프 16개 중 5개와 추격자 2명을 표시하는 LED 안내판"></a>

## 도시

| 도시 | 건물 | 게임 명소 | 열차 정보 |
|---|---|---|---|
| 서울 | 695,313동 | 13곳 | 서울 열린데이터광장 |
| 런던 | 1,202,234동 | 13곳 | 런던 교통국(TfL) |
| 뉴욕 | 1,083,362동 | 16곳 | MTA |

## 게임

- 장소를 누르면 그곳으로 달려가거나 열차를 타고 이동합니다.
- 명소에 도착하면 스탬프를 받습니다. 스탬프를 받으면 추격자가 모두 멀리 이동합니다.
- 추격자가 가까이 오거나 같은 열차, 같은 승강장에 있으면 잡힙니다. 추격자는 일정한 간격으로 한 명씩 늘어납니다.
- 스탬프를 받은 명소 근처에서는 집에 잠시 숨을 수 있습니다.
- 게임을 공유하면 친구가 같은 출발점, 같은 열차, 같은 추격자로 다시 도전할 수 있습니다.

## 지도

- 끌어서 움직이고, 두 손가락이나 마우스 휠로 확대합니다.
- 열차를 누르면 행선지와 다음 역이 표시됩니다.
- 역과 장소를 한국어나 영어 이름으로 검색할 수 있습니다.
- 도시 안에서 위치 사용을 허용하면 지도가 현재 위치에서 열립니다. 위치는 기기 밖으로 전송되지 않습니다.

열차 위치는 추정값입니다. 공공 열차 정보는 열차가 역에 도착하는 시점만 알려 주고 역 사이의 위치는 알려 주지 않으므로, 지도 위의 열차는 실제보다 조금 앞서거나 뒤처질 수 있습니다.

## 도시 데이터

완성된 도시 데이터는 [data/](data/README.md)에 있습니다. 지도가 그리는 높이를 포함한 모든 건물, 지면, 지도에 표시되는 장소, 게임의 거리, 서울과 런던의 지하철 노선망이 포함됩니다. Open Database License로 이용할 수 있으며, 형식 안내는 영어로 작성했습니다.

데이터 파일은 자동으로 생성하므로 파일을 직접 수정하는 풀 리퀘스트는 병합하지 않습니다. 지도의 오류는 이슈로 알려 주시거나, 대부분의 출처인 OpenStreetMap에서 수정해 주세요.

## 제보와 요청

이 레포는 제보와 요청을 받는 곳입니다. 아래와 같은 내용을 [이슈](https://github.com/rxolve/dosirun/issues/new/choose)로 받습니다.

- 이름이 틀렸거나 잘못된 위치에 표시된 장소
- 누락됐거나 실제와 모양이 다른 랜드마크
- 있을 수 없는 위치에 표시된 열차
- 추가를 원하는 화면 언어(지금은 한국어와 영어)
- 동작하지 않는 것

메일(select1.dev@gmail.com)로도 받습니다.

## 출처

- 지도, 런던과 뉴욕의 건물: © OpenStreetMap contributors, ODbL
- 서울의 건물: 국토교통부 GIS건물통합정보, 공공누리 제1유형
- 서울의 열차: 서울 열린데이터광장
- 런던의 건물 높이: © Environment Agency copyright and/or database right 2022. All rights reserved.
- 런던의 열차: Powered by TfL Open Data. Contains OS data © Crown copyright and database rights 2016 and Geomni UK Map data © and database rights [2019]
- 뉴욕의 열차: MTA에서 받은 데이터를 이 사이트의 서버에 저장해 제공합니다. 개인 프로젝트이며, MTA와 제휴하거나 MTA의 라이선스를 받은 서비스가 아닙니다.
- 장면은 [Zpup](https://github.com/rxolve/zpup)으로 그립니다.
- LED 안내판은 [Neo둥근모](https://github.com/neodgm/neodgm) 글꼴(SIL Open Font License 1.1)을 사용합니다.

## 권리

© 2026 rxolve. 서비스의 코드는 공개하지 않으며, 지도 이미지는 재사용을 허락하지 않습니다.

[data/](data/README.md)의 도시 데이터는 [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/)으로 이용할 수 있습니다. 사이트가 제공하는 뉴욕 지하철 노선망은 MTA 데이터로 만들었으므로 이 라이선스에 포함되지 않습니다.
