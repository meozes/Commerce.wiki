# [Milestone](https://dazzling-gorgonzola-d0f.notion.site/e-16e2f624cc2c80d18623f2a08636ce41?pvs=4)

# [요구사항 분석](https://dazzling-gorgonzola-d0f.notion.site/16e2f624cc2c8078ac1de6611084452d?pvs=4)


# Sequence Diagram
![시퀀스 다이어그램 drawio (1)](https://github.com/user-attachments/assets/38a4bb92-ab4f-4c8f-b708-4b894c80dad8)

# Flowchart
  
<img src="https://github.com/user-attachments/assets/a13215af-24cd-4d35-9b5a-793125af09e1" width="350" height="500"/>
<img src="https://github.com/user-attachments/assets/50420c62-f04e-4e4c-a09f-b9925d826f37" width="200" height="500"/>
<img src="https://github.com/user-attachments/assets/6ef7aa0c-5624-444b-963e-e06c2ccbb1b7" width="200" height="900"/>





# [API Spec & Mock API](https://dazzling-gorgonzola-d0f.notion.site/API-Spec-16b2f624cc2c8000a7c8e91dcdd30515?pvs=4)


# ERD
<img width="1143" alt="image" src="https://github.com/user-attachments/assets/35ba63f6-7b45-4260-824c-b3b7b3311712" />

* balance : 잔고 테이블. 유저 당 하나를 가진다.
* balance_history : 잔고 이력 테이블. `transaction_type: USE, CHARGE`
* product : 상품 테이블. 
* orders : 주문 테이블. `order_status: PENDING, COMPLETED, CANCELED`
* order_items : 주문 아이템 테이블. 유저는 한번에 여러 상품을 주문할 수 있다. 
* payments : 결제 테이블. `payments_status: PENDING, COMPLETED, FAILED`
* coupon : 쿠폰 종류 테이블.
* coupon_history : 쿠폰 발급 테이블. 발급 시점, 사용시점, 만료시점에 업데이트 된다. `coupon_status: NEW, USED, EXPIRED`
* sales_statistics : 통계 테이블. 

# Package Structure
