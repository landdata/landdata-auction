---
name: public-sale-finder
description: 공매 물건 찾아줘, 온비드 압류재산 토지, 캠코 공매 아파트 같은 요청의 온비드 공매 진행 물건 탐색과 한 건 상세. Find ongoing Onbid public sale items in Korea by region, use, sale type, asset class, agency, price, rate, failed-bid count, area or bidding period, and read one item's rounds, areas and notice using LandData. Use auction-finder for court auctions. Does not cover bidding itself, past results, tenancy, or title rights.
---

# 공매 물건 찾기

온비드 공매의 진행 물건(입찰진행중·입찰준비중)을 찾고 한 건의 상세를 본다. 도구는 `search_public_sales`, `get_public_sale_detail` 이다.

## 찾기
- 조건은 모두 칸에 싣는다: 지역, 용도(토지·주거용·상업용 묶음이나 세부 이름), 처분방식(매각·임대), 자산구분(압류재산·국유재산·공유재산 등), 집행기관, 가격, 최저가율, 유찰 횟수, 면적, 입찰기간.
- 금액은 원 단위 숫자다. 종류 없이 말한 가격은 최저입찰가 칸이다. `min_`·`max_` 는 경계 값을 포함한다.
- 「지금 입찰할 수 있는 것만」이면 `open_only=true` 다.
- 답의 전체 건수, 상태별 건수, 입찰할 수 있는 건수를 함께 말한다.
- 0건이면 `empty` 칸을 그대로 전하고 무엇을 풀지 묻는다.

## 한 건 상세
- 찾기 결과의 `key` 를 `get_public_sale_detail` 에 넣는다. key 를 지어내지 않는다.
- 답에서 읽을 것: 앞으로의 회차(입찰 시작·마감·개찰·회차별 최저입찰가), 면적 내역(지목·면적·지분), 공고(최초 공고일·배분요구 종기·의뢰 기관), 위치와 이용 현황.
- 상세는 한 달에 볼 수 있는 물건 수에 한도가 있다. 여러 건을 한꺼번에 열기 전에 어느 물건을 볼지 사용자와 좁힌다.

## 밝혀야 할 한계
- 공매에는 임대차 내역, 권리관계, 등기, 감정평가서, 사진, 입찰 결과가 없다. 이 자료를 요청받으면 없다고 말하고 온비드 공고문 확인을 권한다.
- 법원 경매 물건은 여기에 없다(`auction-finder`).
- 공매 물건은 `calc_bid_cost` 로 비용을 계산할 수 없다.
- 상태(입찰진행중·준비중)는 원본이 바뀌는 대로 달라진다. 답에 실린 자료 기준 시각을 함께 전한다.
