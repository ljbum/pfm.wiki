# PFM
## Concept
* 가치를 부여하고 관리하기
* 그래프, 통계 데이터 제공
* 주/월/년 단위 History Matching (Pattern)

## Long Term Plan
1. 현금 자산 관리
1-1. 금융(신용) 자산 관리
2. 무형 자산 관리 (능력, 지식)
2-1. 정보 자산 관리 (뉴스, 트렌드 / 스크랩)
3. 유형 자산 관리 (사물)
4. 인적 자산 관리
5. 생명 자산 관리 (체력, 건강)

## Short Term Plan
* (1. 현금 자산 관리)를 통해 개인 가계부 구현

## Cash Manager
* Cash
```
var Cash = {
  currency: [{
    code: 'KRW'
    measures: [50000, 10000, 5000, 1000, 500, 100, 50, 10]
  },{
    code: 'USD'
    measures: [100, 50, 20, 10, 5, 1, 0.5, 0.25]
  }]
  
};
Cash.earn();
//Cash.earn.prototype.isAnnual = false;
//Cash.earn.prototype.isMonthly = true;

Cash.getTotal();
Cash.lend();
Cash.borrow();
Cash.donate();
Cash.spend();
Cash.save();
```