![all](https://raw.githubusercontent.com/koungkub/soa2019_group8/master/pic/flow_all.jpg)

## Roles
- ลูกค้า
- พนักงาน

## Action ลูกค้า scan QR Code เพื่อยืนยันการเข้าจอดรถ

|Endpoint|Actor|Database|Pros|Cons|
|--------|-----|--------|----|----|
|`GET /parking/entrance`| ลูกค้า | MySQL| 1. ต้องการ ACID <br> 2. ข้อมูลมีโครงสร้างที่ชัดเจน| 1. insert ข้อมูลได้ช้า <br> 2. ต้องรู้ SQL Command|

|Response (2xx)|Response (4xx)|Response(5xx)|
|--------------|--------------|-------------|
|`{"message": "entrance success"}`|`{"message": "can not entrance to parking"}`|`{"message": "internal server error"}`|

## Action ลูกค้า ดูข้อมูลการจอดรถและ ส่วนลด

|Endpoint|Actor|Database|Pros|Cons|
|--------|-----|--------|----|----|
|`GET /parking`|ลูกค้า|MySQL|1. ต้องการ ACID <br> 2. ข้อมูลมีโครงสร้างที่ชัดเจน | 1. query ข้อมูลได้ช้า <br> 2. ต้องรู้ SQL Command|

|Response (2xx)|Response (4xx)|Response(5xx)|
|--------------|--------------|-------------|
|`{"startTime": "1550424459", "discount": [{"amount": 200, "store": "fuji"}, {"amount": 300, "store": "sushi hiro"}], "rate": 500, "amountDiscount": 30}`|`{"message": "can not check your parking information"}`|`{"message": "internal server error"}`|

## Action ลูกค้า scan QR Code เพื่อใช้ส่วนลด

|Endpoint|Actor|Database|Pros|Cons|
|--------|-----|--------|----|----|
|`POST /parking/discount`|ลูกค้า| MySQL|  1. ต้องการ ACID <br> 2. ข้อมูลมีโครงสร้างที่ชัดเจน| 1. insert ข้อมูลได้ช้า <br> 2. ต้องรู้ SQL Command|

|Body|Response (2xx)|Response (4xx)|Response(5xx)|
|----|--------------|--------------|-------------|
|`{"code": "3k9xkafp"}`|`{"message": "applied discount code"}`|`{"message": "can not apply discount code"}`|`{"message": "internal server error"}`|

## Action ลูกค้า scan QR Code เพื่อออกจากที่จอดรถและ จ่ายเงิน
|Endpoint|Actor|Database|Pros|Cons|
|--------|-----|--------|----|----|
|`GET /parking/exit`|ลูกค้า|MySQL|1. ต้องการ ACID <br> 2. ข้อมูลมีโครงสร้างที่ชัดเจน | 1. query ข้อมูลได้ช้า <br> 2. ต้องรู้ SQL Command|

|Response (2xx)|Response (4xx)|Response(5xx)|
|--------------|--------------|-------------|
|`{"amount": 60}`|`{"message": "can not exit parking"}`|`{"message": "internal server error"}`|

## Action พนักงาน กรอกค่าใช้จ่ายของลูกค้าเพื่อ generate QR Code ส่วนลด
|Endpoint|Actor|Database|Pros|Cons|
|--------|-----|--------|----|----|
|`POST /admin/discount`|พนักงาน|redis|1. ต้องการความรวดเร็วในการ generate <br> 2. ไม่ต้องการเก็บข้อมูลแบบถาวร <br> | 1. ข้อมูลอาจสูญหาย|

|Body|Response (2xx)|Response (4xx)|Response(5xx)|
|----|--------------|--------------|-------------|
|`{"amount": 500, "store": "sushi hiro"}`|`{"code": "3k9xkafp"}`|`{"message": "can not exit parking"}`|`{"message": "internal server error"}`|
