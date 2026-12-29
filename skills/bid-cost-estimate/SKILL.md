---
name: bid-cost-estimate
description: 낙찰받으면 비용 얼마나 들어?, 취득세 계산해줘, 3억에 낙찰받으면 총 얼마 같은 요청의 경매 낙찰 부대비용 추정. Estimate the costs beyond the winning bid for one Korean court auction item — acquisition taxes, estimated eviction cost, housing bond burden — using LandData. Do not use for expected winning price, loan or yield calculation, assumed deposits, or public sale items.
---

# 낙찰 비용 추정

경매 물건 한 건을 낙찰받을 때 낙찰가 밖에 드는 비용을 추정한다. 도구는 `calc_bid_cost` 다.

## 순서
1. 물건의 `key` 가 필요하다. 없으면 `search_auctions` 로 먼저 찾는다.
2. 낙찰가(`bid`)를 사용자가 말했으면 원 단위 숫자로 넣는다(3억 = 300000000). 말하지 않았으면 비워 둔다 — 지금의 최저가로 계산된다. 그 사실을 답에 밝힌다.
3. 여러 낙찰가를 견주고 싶어 하면 낙찰가만 바꿔 다시 부르고 표로 나란히 보여 준다.

## 답에 담을 것
- 취득세(취득세·지방교육세·농특세 합산), 명도 추정, 국민주택채권 본인부담금, 합계.
- 낙찰가 + 합계 = 필요한 돈의 어림.
- 계산의 전제를 반드시 함께 적는다.

## 전제와 한계(답에 그대로 밝힌다)
- 취득세는 기본이 **개인 1주택 기준**이다. 다주택·법인이면 `houses`·`corporation`·`adjusted_area` 칸에 넣는다. 조정대상지역인지는 판정하지 않으므로 사용자에게 묻는다.
- 명도 비용은 면적 기준 평균 단가로 낸 **추정**이다. 실제 점유 상황에 따라 크게 달라진다.
- 채권 할인율은 기본 10%다. 사용자가 다른 값을 주면 `bond_discount` 에 넣는다.
- 들어 있지 않은 것: 인수하는 보증금, 법무사 보수, 대출 이자, 미납 관리비.
- 다루지 않는 것: 예상 낙찰가, 대출·수익률 계산, 공매 물건.
- 세금은 추정이며 세무 조언이 아니다. 입찰 전 세무사·법무사 확인을 권한다.
