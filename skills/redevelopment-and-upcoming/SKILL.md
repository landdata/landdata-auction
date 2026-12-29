---
name: redevelopment-and-upcoming
description: 재개발 구역 안 경매 찾아줘, 모아타운 빌라 경매, 예정물건 보여줘, 아직 기일 안 잡힌 경매 같은 요청의 정비구역 안 물건과 예정물건 찾기. Find Korean auction items inside redevelopment or reconstruction zones, or upcoming cases whose sale date is not yet announced, using LandData. Use auction-finder for ordinary ongoing items.
---

# 재개발·재건축 구역 물건과 예정물건

## 재개발·재건축 구역 안 물건 — `search_redevelopment_auctions`
- 지역, 사업(재개발·재건축·모아타운·가로주택), 진행 단계, 구역 이름, 최저가 상한으로 좁힌다. 지정된 구역만 원하면 `designated_only=true` 다.
- 「구역 판정」을 물건마다 적는다. 「구역 지정 전」은 지정 여부와 경계가 바뀔 수 있다는 뜻이다.
- 「조합원 지위 승계」와 「확인할 점」은 줄이지 않고 전한다. 입주권이 나온다거나 현금청산이 아니라고 단정하지 않는다.
- 유찰 횟수·용도·면적까지 함께 걸 때는 `search_auctions` 의 `redevelopment_zone` 칸을 쓴다.
- 목록에 없는 물건을 구역 밖이라고 말하지 않는다. 근거가 확인되지 않은 물건은 빠져 있다.
- 구역 자체의 단계와 고시는 `search_development_plans` 의 `zone_key` 로 본다.

## 예정물건 — `search_upcoming_auctions`
- 경매개시결정은 났지만 매각기일이 공고되지 않은 사건이다. 감정가와 최저가가 없는 것이 정상이다.
- 공고 전에 취하되는 사건이 많다는 점을 함께 적는다. 「추정 용도」는 추정이라고 밝힌다.
- 등기부등본과 소유자·채무자·채권자 이름은 없다. 요청받으면 제공하지 않는다고 말한다.
