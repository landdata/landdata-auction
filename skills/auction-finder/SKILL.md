---
name: auction-finder
description: 경매 물건 찾아줘, 화성시 3억 이하 아파트 경매, 두 번 유찰된 상가 같은 요청의 법원 경매 진행 물건 탐색·선별. Find or shortlist ongoing Korean court auction items by region, address text, use type, price, lowest-price rate, area, failed-bid count, sale date, special conditions or case number using LandData. This finds ongoing court auction items only; use public-sale-finder for Onbid public sales, auction-item-review to read one item in depth, bid-cost-estimate for costs, and auction-market-stats for winning-bid statistics.
---

# 경매 물건 찾기

진행 중인 법원 경매 물건을 조건으로 찾는다. 도구는 `search_auctions` 하나다.

## 결과 원칙
- 사용자가 말한 조건은 하나도 빠뜨리지 않고 칸에 싣는다. 특수조건(대항력 있는 임차인·유치권·법정지상권·지분매각 등)을 빠뜨리면 건수가 크게 달라진다.
- 서버가 알아들은 조건(`understood`)을 답 첫머리에 한 줄로 보여 준다. 사용자가 말한 것과 다르면 그 차이를 먼저 밝힌다.
- 전체 건수(`total`)와 지금 보여 주는 건수를 함께 말한다. 한 번에 20건, 같은 조건으로 10쪽까지다.
- 물건마다 상세 링크를 그대로 붙인다. 링크를 만들거나 고치지 않는다.

## 조건을 칸에 싣는 법
- 금액은 원 단위 숫자다(3억 = 300000000). 종류 없이 「3억 이하」라고 하면 최저가 칸이다. 감정가 칸은 「감정가」라고 말했을 때만 쓴다.
- `min_` 은 이상, `max_` 는 이하(그 값 포함)다. 「넘게·초과·미만」은 정수로 세는 칸에서 1을 옮긴다(두 번 넘게 유찰 → `min_fail=3`).
- 「신건」은 유찰 칸이 아니라 `status=["신건"]` 이다. 상태를 말하지 않으면 「진행」(매각기일이 오늘 이후인 신건·유찰)이다.
- 지역은 한글 이름으로, 여러 곳이면 쉼표로 6곳까지. 단지 이름·번지는 `address` 칸이다.
- 「~ 없는·~ 뺀」 특수조건은 `exclude_specials` 칸이다.

## 답이 비었거나 모호할 때
- 0건이면 답의 `empty` 칸(어느 조건을 풀면 몇 건인지)을 그대로 전하고, 무엇을 풀지 사용자에게 고르게 한다. 조건을 마음대로 풀어 다시 찾지 않는다.
- `candidates` 가 오면(지역·법원 이름을 하나로 못 정함) 후보를 보여 주고 고르게 한다.
- `more` 가 오면 결과가 잘렸다는 뜻이다. 전체 건수를 알리고 조건을 좁힐지 묻는다. 다음 쪽은 회원이 더 보자고 할 때만 부른다.

## 다루지 않는 것
- 종결·매각된 사건의 목록, KB 시세, 예상 낙찰가, 차량·선박, 사람 이름으로 찾기. 요청받으면 다루지 않는다고 말한다.
- 권리 인수 여부·배당의 결론은 이 스킬이 내리지 않는다. 한 건을 깊이 볼 때는 `auction-item-review` 를 쓴다. 재개발 구역 안 물건과 예정물건은 `redevelopment-and-upcoming` 이다.

## 마치기 전 확인
- 사용자가 말한 조건이 `understood` 에 모두 들어 있는가
- 건수와 자료 기준 시각을 밝혔는가(답에 실린 안내 칸을 따른다)
- 금액 「초과·미만」처럼 경계 값이 섞일 수 있는 조건을 밝혔는가
