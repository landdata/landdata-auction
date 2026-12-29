---
name: auction-item-review
description: 이 경매 물건 분석해줘, 2025타경1234 권리관계 봐줘, 임차인 대항력 있어? 같은 요청의 경매 물건 한 건 읽기·유의점 정리. Use when the user wants an evidence-backed reading of one ongoing Korean court auction item — schedule history, sale specification summary, tenants, and registry rights order — using LandData. Do not use for finding items (auction-finder), cost estimates (bid-cost-estimate), or regional statistics (auction-market-stats). Never state a final conclusion on rights assumption, distribution, or an expected winning price.
---

# 경매 물건 한 건 읽기

진행 중인 경매 물건 한 건의 자료를 읽고, 확인된 사실과 유의할 점을 나눠 정리한다. 중심 도구는 `get_auction_detail` 이고, 필요할 때 아래 도구를 더한다.

| 물음 | 도구 |
|---|---|
| 말소기준과 앞선 권리, 임차인 전입일의 앞뒤, 최저가에 낙찰될 때의 예상 배당표 | `analyze_auction_rights` |
| 비슷한 물건의 지난 낙찰 사례(5건까지) | `get_bid_price_reference` |

## 순서
1. 물건을 정한다. 사건번호만 알면 `search_auctions` 의 `case_number` 로 먼저 찾아 `key` 를 얻는다. 한 사건에 물건이 여럿이면 어느 물건인지 묻는다.
2. `get_auction_detail` 을 부른다. 권리관계는 등기와 임차인을 함께 봐야 해서 한 묶음으로 온다.
3. 아래 차례로 정리한다.

## 정리 차례
- **기본**: 소재지, 용도, 감정가, 최저가와 최저가율, 유찰 횟수, 다음 매각기일.
- **기일 내역**: 유찰·변경·정지 흐름. 기일이 바뀐 적이 있으면 밝힌다.
- **매각물건명세서 요약**: 최선순위 설정일, 소멸하지 않는 권리, 임차인 비고, 비고란.
- **임차인**: 전입일·확정일자·보증금·배당요구 여부. 최선순위 설정일과 전입일의 앞뒤를 날짜로 나란히 보여 준다.
- **등기 권리 순서**: 갑구·을구를 접수일 순으로, 금액과 권리 종류.
- **없는 자료**: 답의 「없는 자료」 칸에 든 것은 「자료 없음」으로 그대로 적는다. 없는 것을 추측으로 채우지 않는다.

## 반드시 지킬 것
- **결론을 내리지 않는다.** 인수 여부, 배당액, 대항력 성립, 예상 낙찰가는 「단정」하지 않는다. 날짜와 금액의 앞뒤 사실을 보여 주고, 「이 점은 매각물건명세서 원문과 전문가 확인이 필요하다」고 적는다.
- **사실과 해석을 나눈다.** 자료에 적힌 것과 그로부터 읽은 것을 다른 문단에 쓴다.
- **개인 이름은 가려져 있다.** 가려진 이름을 풀려고 하거나 다른 자료로 채우지 않는다.
- **원본 파일은 없다.** 감정평가서·등기부 원본은 이 연결에 없다. 답의 「문서 보기」 주소로 사이트에서 확인하게 안내한다.
- **자료 기준 시각을 밝힌다.** 경매 정보는 수시로 바뀐다. 입찰 전에는 법원 공고를 다시 확인하라고 적는다.
- 예상 배당표, 낙찰 사례는 그 물건의 예상 낙찰가가 아니다. 가정(최저가 낙찰·지난 통계)을 함께 적는다.
- 상세는 한 달, 낙찰 사례는 하루 한도가 있다. 여러 건을 비교하려면 먼저 목록에서 좁힌다.
