# 랜드데이터 경매 공매 부동산DATA (LandData Auction)

랜드데이터의 법원 경매·온비드 공매 자료를 AI에서 쓰는 플러그인입니다. 진행 물건 찾기, 한 건의 권리 자료 읽기, 낙찰 비용 추정, 매각기일표와 연도별 접수·낙찰 건수, 재개발·재건축 구역 물건, 예정물건, 토지·실거래·아파트·입지 조사를 지원합니다.

작업 절차를 담은 스킬과 자료 조회용 MCP 연결이 들어 있습니다.

## 설치

클로드 코드에서 아래 한 줄을 입력합니다.

```text
/plugin install landdata-auction --marketplace landdata/landdata-auction
```

## 제공 스킬

| 스킬 | 주요 기능 | 폴더 |
|---|---|---|
| 경매 물건 찾기 | 지역·용도·가격·유찰 횟수·특수조건 등으로 진행 물건을 찾고, 알아들은 조건과 건수를 밝힙니다. | `auction-finder` |
| 공매 물건 찾기 | 온비드 진행 물건을 찾고 한 건의 회차·면적·공고를 봅니다. | `public-sale-finder` |
| 경매 물건 한 건 읽기 | 기일·명세서·임차인·등기 권리 순서를 정리하고 유의할 점을 짚습니다. 결론은 내리지 않습니다. | `auction-item-review` |
| 낙찰 비용 추정 | 취득세·명도 추정·채권 부담금을 전제와 함께 계산합니다. | `bid-cost-estimate` |
| 접수·낙찰 건수와 기일표 | 올해·작년의 접수·낙찰 건수(전국·시도)와 법원별 매각기일을 봅니다. | `auction-market-stats` |
| 재개발·재건축 구역 물건과 예정물건 | 정비구역 안 경매·공매 물건과 아직 기일이 공고되지 않은 사건을 찾습니다. | `redevelopment-and-upcoming` |
| 토지·실거래·입지 조사 | 필지 정보, 실거래, 아파트 단지, 학교·상권·교통, 개발구역을 봅니다. | `property-research` |

연결 상태를 확인하는 `setup` 스킬도 들어 있습니다.

## 계정과 인증

랜드데이터 회원이 아니어도 쓸 수 있습니다. 처음 자료를 요청하면 브라우저에 연결 확인 화면이 열리고, 파란 단추(「연결하기」)를 누르면 됩니다. 열쇠나 비밀번호를 대화에 입력하지 않습니다. 한 달에 볼 수 있는 물건 수에는 한도가 있습니다.

## 사용 예시

```text
화성시에서 최저가 3억 이하이고 한 번 이상 유찰된 아파트 경매를 찾아주세요.
```
```text
2025타경1234 물건의 임차인과 등기 권리 순서를 정리해 주세요.
```
```text
이 물건을 3억 2천만 원에 낙찰받으면 세금과 부대비용이 얼마나 들까요?
```
```text
올해 경매 접수 건수와 낙찰 건수를 작년과 비교해 보여주세요.
```
```text
경기도 압류재산 공매 토지 중 지금 입찰할 수 있는 것을 찾아주세요.
```

## 다루는 범위와 한계

- 지난 낙찰 사례는 물건 하나와 비슷한 것 5건까지만 보여 줍니다. 지난 공매, KB 시세, 예상 낙찰가, 차량·선박은 다루지 않습니다.
- 권리 인수 여부·배당·대항력의 결론은 내리지 않습니다. 자료에 적힌 사실과 유의할 점만 정리합니다.
- 개인 이름은 가려서 제공합니다. 감정평가서·등기부 원본 파일은 들어 있지 않습니다.
- 경매 정보는 수시로 바뀝니다. 답에 자료 기준 시각이 함께 나오며, 입찰 전에는 법원 공고를 다시 확인하셔야 합니다.

## 라이선스와 개인정보

이 폴더의 스킬 문서와 설정 파일은 MIT 라이선스입니다(`LICENSE.md`). 랜드데이터 MCP 서버로 제공되는 데이터와 서비스에는 랜드데이터 이용약관이 적용되며, 라이선스는 데이터의 재배포·재판매 권한을 주지 않습니다.

- 개인정보처리방침(Privacy): https://mcp.landata.co.kr/guide#privacy

## 구성

```
.claude-plugin/plugin.json
.claude-plugin/marketplace.json
.claude-plugin/icon.png
.mcp.json
skills/
  auction-finder/SKILL.md
  public-sale-finder/SKILL.md
  auction-item-review/SKILL.md
  bid-cost-estimate/SKILL.md
  auction-market-stats/SKILL.md
  redevelopment-and-upcoming/SKILL.md
  property-research/SKILL.md
  setup/SKILL.md
LICENSE.md
README.md
```
