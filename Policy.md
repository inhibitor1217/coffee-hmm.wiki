커피흠 비즈니스 정책을 정리합니다 :)


***


## 커피흠 메뉴 정책

### 기본 정책

1. category 는 `coffee` / `nonCoffee` / `dessert` 로 구분한다.
2. 음료 가격은 더 낮은 가격을 primary price 로 가져간다. 
    - `priceOption.iced`이 null 인 경우 hot, cold 가격 동일
3. 음료 가격이 hot/cold 다른 경우 `priceOption` 을 사용한다.
4. 메뉴 이름에 특수문자를 사용하지 않는다.
5. 메뉴 이름 postfix로 (소괄호)는 piece, scoop, 원두 이름 등을 기입할 때 사용한다.
6. Flavor, 원두의 종류는 독립적인 메뉴 1개로 간주한다. 
    - 예시 : 티라미수, 말차 티라미수, 아메리카노(Chillin), 아메리카노(Float)


### 부분 정책
- 공통적인 메뉴명은 아래와 같이 통일한다.
    - 카페 라떼(Cafe Latte) : 라떼, 카페라떼
    - 카페 모카(Cafe Mocha) : 모카, 모카 라떼, 카페 모카
    - 카라멜 마끼아또(Caramel Macchiato) : 마끼아또, 카라멜 마끼아또
    - 그린티 라떼 : 녹차 라떼, 그린티 라떼
    - xx 에이드(xx Ade)
    - xx 라떼(xx Latte)
    - 케이크 : 케잌, 케이크
- 일반적인 flavor 의 영문명은 아래와 같이 통일한다.
    - 초코 : Chocolate
    - 바닐라 : Vanilla
    - 말차, 맛차 : Matcha
    - 헤이즐, 헤이즐넛 : Hazelnut
    - 유자 : Citron
- 가격 추가 옵션은 다음과 같다.
    - iced : 아이스
    - shot : 샷 추가
    - spread : 잼, 크림치즈 등 스프레드 식품 추가
    - topping : 아이스크림 등 토핑 추가
    - decaffeinated : 디카페인 원두

***
