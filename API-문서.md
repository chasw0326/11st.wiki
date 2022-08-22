## Index

| 대분류   | 기능                          | method | URI                                  |
|----------|-------------------------------|--------|--------------------------------------|
| Product  | [상품조회](#1-1-상품조회)                      | GET   | /api/products/{displayDate}           |
|          | [상품주문](#1-2-상품주문)                        | POST   | /api/order            |
|          | [주문조회(n개월)](#1-3-주문조회)     | GET    | /api/history/period/{period}               |
|          | [주문조회(start~end)](#1-4-주문조화) | GET    | /api/history/range/{startAt}/{endAt}              |
|          | [주문취소](#1-5-주문취소)            | DELETE    | /api/order/{orderId}      |


# 1. Product 

## 1-1. 상품조회

- 상품조회

### URL

- `GET /api/products/{displayDate}`

### request

| param        | type | required | description                 |
|--------------|------|----------|-----------------------------|
| displayDate    | url | true     | 전시날짜 ex)2022-08-23 00:00:00        |


#### Request 예시
- `/api/products/2022-08-23 00:00:00`


#### Response 예시
```json
[
    {
        "productId": 1,
        "name": "ddr4",
        "price": 20000,
        "stock": 99995,
        "sellerId": 1,
        "sellerName": "삼성전자",
        "productState": "SALE"
    },
    {
        "productId": 2,
        "name": "ddr3",
        "price": 10000,
        "stock": 19997,
        "sellerId": 1,
        "sellerName": "삼성전자",
        "productState": "SALE"
    },
    {
        "productId": 8,
        "name": "2021년도 한정판 티셔츠",
        "price": 500000,
        "stock": 100,
        "sellerId": 3,
        "sellerName": "샤넬",
        "productState": "STOP"
    }
]
```

- 성공(200)

- 실패
    - displayDate 날짜 형식 틀릴 때(400)
```json
{
    "message": "잘못된 날짜 입니다."
}
```

## 1-2. 상품주문

- 상품주문

### URL

- `POST /api/order`

### Request

| param        | type | required | description                 |
|--------------|------|----------|-----------------------------|
| x-user-id    | header | true     |    사용자id    |
| productIds    | body | true     |    주문할 상품pk 리스트    |
| quantity    | body | true     |    주문수량 리스트(productIds랑 동일 사이즈)    |
| address    | body | true     |    주문주소   |
| orderAmount    | body | true     |    주문 금액    |


#### Request 예시

```json
{
    "orderAmount" : 39000000,
    "productIds" : [1,2,3],
    "quantity" : [3,5,2],
    "address" : "서울시 중구"
}
```
#### Response 예시

- 성공(200)

- 실패
* productIds와 quantity가 다를 때(400)
```json
{
    "message": "상품갯수랑 주문수량이 다릅니다."
}
```
* 재고 부족(400)
```json
{
    "message": "out of stock"
}
```
* 판매중지된 상품일때(400)
```json
{
    "message": "상품 판매가 중지된 상품입니다."
}
```
* 주문금액이 부족할때(400)
```json
{
    "message": "주문금액이 부족합니다."
}
```
   - 주소지가 null 일때(409)
```json
{
    "message": {
        "exception": "MethodArgumentNotValidException",
        "errors": {
            "address": "공백일 수 없습니다"
        }
    }
}
```
*  주문금액이 음수일때(409)
```json
{
    "message": {
        "exception": "MethodArgumentNotValidException",
        "errors": {
            "orderAmount": "0보다 커야 합니다"
        }
    }
}
```
---
## 1-3. 주문조회

- 최근 n개월의 나의 주문조회 

### URL

- `GET /api/history/period/{period}`

### request

| param        | type | required | description                 |
|--------------|------|----------|-----------------------------|
| x-user-id    | header | true     |    사용자id    |
| period    | url | true     | 개월 ex) 3       |


#### Request 예시

- 최근 3개월 주문조회 <br>
`api/history/period/3`

#### Response 예시

- 성공(200)
```json
[
    {
        "orderId": 1,
        "address": "경기도 용인시 수지구",
        "orderProducts": [
            {
                "productName": "ddr4",
                "productPrice": 20000,
                "quantity": 1
            },
            {
                "productName": "ddr3",
                "productPrice": 10000,
                "quantity": 1
            },
            {
                "productName": "ddr5",
                "productPrice": 40000,
                "quantity": 1
            }
        ],
        "orderAmount": 70000
    },
    {
        "orderId": 2,
        "address": "경기도 용인시 수지구",
        "orderProducts": [
            {
                "productName": "핸드백",
                "productPrice": 20000000,
                "quantity": 3
            },
            {
                "productName": "코트",
                "productPrice": 45000000,
                "quantity": 5
            }
        ],
        "orderAmount": 285000000
    },
    {
        "orderId": 7,
        "address": "경기도 용인시 수지구",
        "orderProducts": [
            {
                "productName": "ddr4",
                "productPrice": 20000,
                "quantity": 3
            },
            {
                "productName": "ddr3",
                "productPrice": 10000,
                "quantity": 1
            },
            {
                "productName": "ddr5",
                "productPrice": 40000,
                "quantity": 2
            }
        ],
        "orderAmount": 150000
    }
]
```

- 실패
    - period가 1~12를 벗어날 때(400)

```json
{
    "message": "잘못된 기간입니다."
}
```
---

## 1-4. 주문조회

- 범위내의 주문 조회 (시작일, 종료일) 

### URL

- `GET /api/history/range/{startAt}/{endAt}`

### request

| param        | type | required | description                 |
|--------------|------|----------|-----------------------------|
| x-user-id    | header | true     |    사용자id    |
| startAt    | url | true     | 시작일       |
| endAt    | url | true     | 종료일       |


#### Request 예시

- 2022년6월1일 ~ 2022년10월1일까지의 주문조회 <br>
`api/history/range/2022-06-01 00:00:00/2022-10-01 00:00:00`

#### Response 예시

- 성공(200)
```json
[
    {
        "orderId": 7,
        "address": "경기도 용인시 수지구",
        "orderProducts": [
            {
                "productName": "ddr4",
                "productPrice": 20000,
                "quantity": 3
            },
            {
                "productName": "ddr3",
                "productPrice": 10000,
                "quantity": 1
            },
            {
                "productName": "ddr5",
                "productPrice": 40000,
                "quantity": 2
            }
        ],
        "orderAmount": 150000
    },
    {
        "orderId": 8,
        "address": "서울시 중구",
        "orderProducts": [
            {
                "productName": "ddr4",
                "productPrice": 20000,
                "quantity": 3
            },
            {
                "productName": "ddr3",
                "productPrice": 10000,
                "quantity": 5
            },
            {
                "productName": "ddr5",
                "productPrice": 40000,
                "quantity": 2
            }
        ],
        "orderAmount": 190000
    }
]
```

- 실패
    - startAt, endAt 형식이 틀릴때(400)

```json
{
    "message": "잘못된 기간입니다."
}
```
---

## 1-5. 주문취소

- 주문취소(부분취소, 전체취소 가능)

### URL

- `DELETE /api/order/{orderId}`

### request

| param        | type | required | description                 |
|--------------|------|----------|-----------------------------|
| x-user-id    | header | true     |    사용자id    |
| orderId    | url | true     | 주문id       |
| cancelAmount    | body | true     | 취소금액(특정상품 가격만큼 요청하면 부분취소)       |


#### Request 예시

- 1번 아이디의 주문취소
`/api/order/1`

```json
{
    "cancelAmount" : 200000000
}
```

#### Response 예시

- 성공(200)
* 배송준비중이면 판매자자 직접 처리하도록 Cancel 엔티티 생성(즉시 주문취소X)
* 특정상품만 취소시키고 싶은 경우, 취소금액을 상품금액만큼 설정후 요청

`부분 취소 예시`
```json
{
        "orderId": 8,
        "address": "서울시 중구",
        "orderProducts": [
            {
                "productName": "ddr4",
                "productPrice": 20000,
                "quantity": 3
            },
            {
                "productName": "ddr3",
                "productPrice": 10000,
                "quantity": 5
            }
        ],
        "orderAmount": 110000
}
여기서 ddr3만 취소시키고 싶으면 취소금액으로 50000을 요청으로 보낸다. 
```

- 실패
* 취소금액이 음수일때(400)

```json
{
    "message": {
        "exception": "MethodArgumentNotValidException",
        "errors": {
            "cancelAmount": "0보다 커야 합니다"
        }
    }
}
```

* 본인이 아닌 사람이 삭제시도(400)

```json
{
    "message": "본인이 아니면 취소할 수 없습니다."
}
```

* 배송완료 or 배송중 상품에 취소 시도(400)

```json
{
    "message": "주문 취소 불가."
}
```
---