# Act 3 — บันทึกผลทดสอบ authentication และ authorization
ชื่อเล่น: โช  เลขที่: 4

| กรณีตรวจ | ผลที่คาด | ผลที่ตรวจจริง | สถานะ (ผ่าน/ไม่ผ่าน/ยังไม่ได้ตรวจ) |
| --- | --- | --- | --- |
| ไม่มี cookie: products | 401 และ UNAUTHENTICATED | `401 {"error":{"code":"UNAUTHENTICATED"}}` | ผ่าน |
| unknown session: products | 401 และ UNAUTHENTICATED | `401 {"error":{"code":"UNAUTHENTICATED"}}` | ผ่าน |
| buyer: products | 200 และรายการสินค้าตาม contract | `200 {"data":[...]}` | ผ่าน |
| buyer: admin audit | 403 และ FORBIDDEN; ไม่มีข้อมูล audit | `403 {"error":{"code":"FORBIDDEN"}}` | ผ่าน |
| admin: admin audit | 200 และ data.allowed เป็น true | `200 {"data":{"allowed":true}}` | ผ่าน |
| bun test | 4 tests ผ่าน | 4 pass, 0 fail | ผ่าน |
| bun run check | คำสั่งสำเร็จ | lint, typecheck และ test ผ่าน | ผ่าน |
| curl ไม่มี cookie: products | 401 และ UNAUTHENTICATED | `HTTP/1.1 401` `{"error":{"code":"UNAUTHENTICATED"}}` | ผ่าน |
| curl buyer: products | 200 และรายการสินค้าตาม contract | `HTTP/1.1 200` `{"data":[...]}` | ผ่าน |
| curl buyer: admin audit | 403 และ FORBIDDEN; ไม่มีข้อมูล audit | `HTTP/1.1 403` `{"error":{"code":"FORBIDDEN"}}` | ผ่าน |
| curl admin: admin audit | 200 และ data.allowed เป็น true | `HTTP/1.1 200` `{"data":{"allowed":true}}` | ผ่าน |

บันทึก output จริงของ test/check และ status/body จาก curl:

### bun test

```bash
cho@nicotine:/mnt/c/Users/choti/course-work/Scaffold-Microservice-and-Web-Development$ bun test test/auth.test.ts 
bun test v1.4.5 (a7733435c)

microservices/test/auth.test.ts:
✓ rejects a request without a session [6.09ms]
✓ rejects an unknown session [0.21ms]
✓ allows buyer products but denies admin audit [0.42ms]
✓ allows the seeded admin session to access admin audit [0.08ms]

 4 pass
 0 fail
 10 expect() calls
Ran 4 tests across 1 file. [804.00ms]
cho@nicotine:/mnt/c/Users/choti/course-work/Scaffold-Microservice-and-Web-Development/microservices$ bun run check
$ bun run lint && bun run typecheck && bun run test
$ eslint .
$ tsc --noEmit
$ bun test
bun test v1.4.5 (a7733435c)

test/auth.test.ts:
✓ rejects a request without a session [5.59ms]
✓ rejects an unknown session [0.22ms]
✓ allows buyer products but denies admin audit [0.36ms]
✓ allows the seeded admin session to access admin audit [0.09ms]

test/catalog.test.ts:
✓ คืน fixture ทั้งหมดเมื่อไม่ส่ง available [8.07ms]
✓ กรอง available=true [0.31ms]
✓ กรอง available=false [0.14ms]
✓ ปฏิเสธ available=yes ด้วย error body ตามข้อเสนอ [0.27ms]
✓ ปฏิเสธ available= ด้วย status และ body เดียวกัน [0.08ms]

test/health.test.ts:
✓ health route > returns the validated health response [0.47ms]

test/week2-product.test.ts:
✓ quantity 1 [0.05ms]
✓ quantity 2 [0.01ms]
✓ quantity 5
✓ zero quantity
✓ quantity above five
✓ fractional quantity [0.01ms]
✓ unavailable product [0.01ms]
✓ product remains unchanged [0.02ms]
✓ unavailable pen product

src/db/schema.test.ts:
✓ ข้อมูลถูกต้องบันทึกสำเร็จและ isActive เริ่มต้นเป็น true [20.91ms]
✓ code ซ้ำถูกปฏิเสธด้วย UNIQUE [13.74ms]
✓ name เป็น NULL ถูกปฏิเสธด้วย NOT NULL [14.25ms]
✓ id เป็น NULL ถูกปฏิเสธด้วย NOT NULL [14.03ms]

 23 pass
 0 fail
 37 expect() calls
Ran 23 tests across 5 files. [1234.00ms]
```

```bash
cho@nicotine:/mnt/c/Users/choti/course-work/Scaffold-Microservice-and-Web-Development$ curl -i http://localhost:3000/api/v1/week7/demo/products
HTTP/1.1 401 Unauthorized
Content-Type: application/json;charset=utf-8
Date: Wed, 09 Dec 2026 15:58:08 GMT
Content-Length: 36

{"error":{"code":"UNAUTHENTICATED"}}

cho@nicotine:/mnt/c/Users/choti/course-work/Scaffold-Microservice-and-Web-Development$ curl -i -H 'Cookie: demo_session=week7-test-buyer' \http://localhost:3000/api/v1/week7/demo/productshost:3000/api/v1/week7/demo/products
HTTP/1.1 200 OK
Content-Type: application/json;charset=utf-8
Date: Wed, 09 Dec 2026 15:58:53 GMT
Content-Length: 135

{"data":[{"id":"res-201","code":"ADP-USB-C-01","name":"USB-C Adapter"},{"id":"res-202","code":"KBD-WL-02","name":"Wireless Keyboard"}]}

cho@nicotine:/mnt/c/Users/choti/course-work/Scaffold-Microservice-and-Web-Development$ curl -i -H 'Cookie: demo_session=week7-test-buyer' \http://localhost:3000/api/v1/week7/demo/admin/auditdit
HTTP/1.1 403 Forbidden
Content-Type: application/json;charset=utf-8
Date: Wed, 09 Dec 2026 16:01:38 GMT
Content-Length: 30

{"error":{"code":"FORBIDDEN"}}

cho@nicotine:/mnt/c/Users/choti/course-work/Scaffold-Microservice-and-Web-Development$ curl -i -H 'Cookie: demo_session=week7-test-admin' \http://localhost:3000/api/v1/week7/demo/admin/audit/api/v1/week7/demo/admin/audit
HTTP/1.1 200 OK
Content-Type: application/json;charset=utf-8
Date: Wed, 09 Dec 2026 16:02:23 GMT
Content-Length: 25

{"data":{"allowed":true}}

```