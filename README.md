# ai_dc2-lab

국내 데이터센터 공개 데이터로 AI 데이터센터(AI DC) 상면 탐색·매칭을 시뮬레이션하는 실험 저장소.

## aidc-match-poc

`aidc-match-poc/index.html` — 빌드 없이 브라우저로 여는 단일 HTML (React 18 + Tailwind CDN, 지도는 SVG).

- **실데이터:** PeeringDB `GET /api/fac?country=KR` (이름, 운영사, 주소, 좌표, 네트워크·IX·캐리어 수, 전력 사양, 변전소 이중화 등).
  호출이 막히면 페이지에 들어 있는 2026-12-14 PeeringDB 원본 사본(47곳)으로 동작한다. 좌표가 없는 11곳은 지도에 찍지 않는다.
- **지도:** 통계청 2013 시도 경계(southkorea-maps)를 SVG로 그린다. 점 크기 = PeeringDB 입점 네트워크 수.
- **추정 스펙(실매물 아님):** `FNV-1a(facility.id + salt)` → `Mulberry32`로 랙당 전력·냉각·바닥 하중·가용 랙·RFS·kW 단가·매칭률을 결정론적으로 만든다. 화면에서는 50% 투명하게 표시한다.
- 간이 월 TCO 계산기, NDA 확인 요청(리드는 브라우저 localStorage에만 저장).

> 본 전력·가용량·단가는 시장 기준 추정치이며, 실제 상면 및 최종 견적은 NDA 체결 후 확정됩니다.

URL 파라미터: `?salt=<문자열>` 솔트 고정, `?source=snapshot` 내장 사본 강제.
