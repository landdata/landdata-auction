---
name: auction-market-stats
description: 올해 경매 접수 몇 건이야?, 작년 서울 낙찰 건수, 다음 주 수원지방법원 매각기일 같은 요청의 연도별 접수·낙찰 건수와 법원별 매각기일표. Use when the user asks how many court auction cases were filed or sold this year or last year nationwide or by province, or wants a court-by-court sale date schedule, using LandData. Winning-bid rate and other ratio statistics are not available yet. Do not use for individual past sale cases, a specific item's expected winning price, market prices, or public sales.
---

# 접수 · 낙찰 건수와 매각기일표

올해·작년의 접수·낙찰 건수(`get_sale_stats`)와 법원별 매각기일표(`get_court_schedule`)를 읽어 준다.

## 접수 · 낙찰 건수
- 전국과 시·도의 올해·작년 숫자가 답의 「연도별 건수」에 있다. 「읽기」의 기간(예: 2026년 1월~11월)을 함께 말한다.
- 접수는 사건 수(경매개시결정일 기준), 낙찰은 물건 수라 서로 나누어 비율을 만들지 않는다.
- 낙찰률·낙찰가율·평균 응찰자 수·월별 흐름과 시·군·구 아래, 용도별 통계는 준비 중이다. 다른 자료로 어림하지 않고 준비 중이라고 알린다.
- 「지금 진행 물건 몇 건」은 여기가 아니라 `search_auctions`(공매는 `search_public_sales`)에 `count_only=true` 로 묻는다. 목록 없이 숫자만 나온다.

## 매각기일표
- 날짜·법원별로 그날의 진행 물건 수, 신건 수, 기일이 바뀐 물건 수, 입찰 시각을 준다.
- 기간은 한 번에 31일까지, 안 주면 오늘부터 14일이다. 법원 이름이나 물건 소재지 지역으로 좁힌다.
- 그날의 물건 목록은 기일표에 없다. 목록이 필요하면 `search_auctions` 에 법원과 `sale_from`·`sale_to` 를 넣어 찾는다.

## 다루지 않는 것
- 낙찰 사례 전체 목록, 지난 기일의 결과, KB 시세, 공매 일정과 공매 통계. 물건 하나와 비슷한 사례 5건은 `get_bid_price_reference` 가 준다.

## 마치기 전 확인
- 기간과 지역을 답 첫머리에 밝혔는가(`understood`)
- 준비 중인 통계를 짐작한 값으로 채우지 않았는가
- 답의 「읽기」 글과 다르게 해석한 곳이 없는가
