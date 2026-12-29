---
name: property-research
description: 이 땅 공시지가랑 용도지역 알려줘, 봉담읍 토지 실거래, 이 아파트 최근 거래, 이 동네 학교·상권·지하철, 근처 개발 계획 같은 요청의 토지·실거래·아파트·입지·개발 조사. Research Korean land parcels, reported real transactions, apartment complexes, neighborhood facilities, development zones and transport plans using LandData. Not for listing prices, KB prices or price predictions.
---

# 토지·실거래·입지 조사

## 무엇을 어느 도구로
| 물음 | 도구 |
|---|---|
| 한 필지의 지목·면적·공시지가·지역지구·건축물대장, 둘레 국공유지 | `get_land_info` |
| 동네의 토지·단독·상가·공장·빌라·오피스텔 실거래 | `search_real_transactions` |
| 아파트 단지 찾기, 단지 한 곳의 실거래·공시가격 | `search_apartments`(단지가 하나면 상세까지) |
| 학교·교통·상권·동네 통계 | `get_area_profile` |
| 재개발·택지·산업단지 구역, 신설 철도·계획 도로 | `search_development_plans` |

- 경매 물건을 보던 중이면 그 물건의 `key` 를 그대로 자리로 쓴다(`get_land_info`, `get_area_profile`, `search_development_plans`).
- 주소는 지번 주소로 넣는다. 도로명 주소는 풀지 못한다.

## 지킬 것
- 실거래 가운데값은 시세가 아니다. 건수와 기간을 값 옆에 적는다. 최근 한 달은 신고가 덜 들어와 있다.
- 토지·단독·상가의 번지는 국토교통부가 일부를 가려 공개한 것이다. 어느 필지인지 추측하지 않는다.
- 「대략」으로 표시된 교통 노선과 등급이 낮은 개발구역은 그 표시를 함께 적는다.
- 개발 계획이 자료에 없다는 것은 계획이 없다는 뜻이 아니다.
- KB 시세, 매물 호가, 가격 전망은 다루지 않는다.
