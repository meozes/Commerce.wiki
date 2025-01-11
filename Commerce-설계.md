# [Milestone](https://dazzling-gorgonzola-d0f.notion.site/1782f624cc2c801b9503ec6f5311da8e?v=1782f624cc2c81adbab0000c1ea485bb&pvs=4)

# [요구사항 분석](https://dazzling-gorgonzola-d0f.notion.site/16e2f624cc2c8078ac1de6611084452d?pvs=4)


# Sequence Diagram
![시퀀스 다이어그램 drawio (1)](https://github.com/user-attachments/assets/38a4bb92-ab4f-4c8f-b708-4b894c80dad8)

# Flowchart
![image](https://github.com/user-attachments/assets/015e70d3-e62f-4772-8e06-8f047e181254)
  

# [API Spec](https://dazzling-gorgonzola-d0f.notion.site/API-Spec-16b2f624cc2c8000a7c8e91dcdd30515?pvs=4)


# ERD
<img width="1159" alt="image" src="https://github.com/user-attachments/assets/8db341eb-0189-4a19-8980-8c0375439dc7" />

* balance : 잔고(계좌) 테이블
   * 유저 당 하나를 가진다.
* balance_history : 잔고 이력 테이블
   * `transaction_type: USE, CHARGE`
* product : 상품 테이블
* stock : 재고 테이블
* order : 주문 테이블
   *  `order_status: PENDING, COMPLETED, CANCELED`
* order_item : 주문 아이템 테이블
   * 유저는 한번에 여러 상품을 주문할 수 있다. 
* payment : 결제 테이블
   * `payments_status: PENDING, COMPLETED, FAILED`
* coupon : 쿠폰 종류 테이블
* issued_coupon : 쿠폰 발급 내역 테이블
   * 발급 시점, 사용 시점, 만료 시점에 업데이트 된다. 
   * `coupon_status: NEW, USED, EXPIRED` 
   * 주문 하나 당 하나의 쿠폰 사용이 가능하다.

# Package Structure
```
├── interfaces
│   ├── common
│   ├── balance
│   │   ├── controller
│   │   ├── request
│   │   └── response
│   ├── orders
│   ├── product
│   ├── payments
│   ├── coupon
│   └── sales
│
├── domain
│   ├── balance
│   │   ├── entity
│   │   ├── exception
│   │   ├── model
│   │   ├── usecase
│   │   └── repository
│   ├── orders
│   ├── product
│   ├── payments
│   ├── coupon
│   └── sales
│
└── infrastructure
    ├── config
    ├── balance
    │   └── balanceRepositoryImpl
    ├── orders
    ├── product
    ├── payments
    ├── coupon
    └── sales

```


