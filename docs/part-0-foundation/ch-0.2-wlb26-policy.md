# ch-0.2 — WLB26 Policy: E2E Business Process Test

> **ระดับ:** ทุก Level — นี่คือ policy ที่ทุกคนต้องปฏิบัติตาม
> **เวลาอ่าน:** ~15 นาที
> **เวลา Lab:** ไม่มี

---

## วัตถุประสงค์

หลังจากอ่าน chapter นี้จบ คุณจะรู้:

- WLB กำหนดขอบเขต E2E Business Process Test อย่างไร
- ทำไม UI test ถึงครอบคลุมแค่ Success scenarios
- ทำไม API test ถึงต้องครอบคลุม Success และ Alternative scenarios
- Testing Pyramid ของ Mike Cohn เกี่ยวข้องกับ WLB policy อย่างไร

---

## WLB26 Policy (ข้อกำหนดหลัก)

WLB กำหนด E2E Business Process Test ไว้ 2 ระดับ:

```
E2E Business Process Test
│
├── ระดับที่ 1: Web UI
│   └── Success scenarios เท่านั้น
│       ตาม Business Condition
│
└── ระดับที่ 2: API
    ├── Success scenarios
    └── Alternative scenarios
        ตาม Business Condition
```

---

## Testing Pyramid — Mike Cohn

WLB อ้างอิง Testing Pyramid ของ Mike Cohn
เพื่อกำหนดสัดส่วนและขอบเขตของแต่ละ layer:

```
       /\
      /  \
     / UI \            ← น้อย, ช้า, maintenance สูง
    /──────\
   / Service\          ← ปานกลาง
  / (API)    \
 /────────────\
/     Unit     \       ← มาก, เร็ว, ถูก
/────────────────\
```

---

## ทำไม UI ถึงครอบคลุมแค่ Success?

UI test อยู่บนสุดของ Testing Pyramid —
มี cost สูงที่สุดในทุกด้าน:

| ด้าน | รายละเอียด |
|------|-----------|
| ความเร็ว | ช้ากว่า API test 10–50 เท่า |
| ความเสถียร | Flaky ได้ง่ายจาก UI rendering |
| Maintenance | เปลี่ยน UI → ต้องแก้ test |
| ค่าใช้จ่าย | Resource สูงกว่า API และ Unit test |

WLB จึงกำหนดให้ UI test:

- ครอบคลุมเฉพาะ Happy Path ที่ business สำคัญที่สุด
- 1 Business Process = 1 Success scenario ผ่าน UI
- Alternative และ Exception scenarios
  → ให้ API layer รับผิดชอบแทน

---

## ทำไม API ถึงต้องครอบคลุม Success + Alternative?

API test อยู่ใน Service layer ของ Testing Pyramid:

| ข้อได้เปรียบ | รายละเอียด |
|-------------|-----------|
| ความเร็ว | เร็วกว่า UI test 10–100 เท่า |
| ความเสถียร | ไม่ขึ้นกับ UI rendering — ไม่ flaky |
| ความครอบคลุม | เข้าถึง boundary condition ได้ตรงกว่า |

WLB กำหนดให้ API test ครอบคลุม:

| Scenario Group | ความหมาย | ตัวอย่าง |
|---------------|---------|---------|
| **Success** | ทุกอย่างเป็นไปตามเงื่อนไขปกติ | ส่ง request ถูกต้อง ได้ผลลัพธ์ที่คาดหวัง |
| **Alternative** | เงื่อนไขแตกต่างจากปกติ แต่ยังอยู่ใน business rule | ข้อมูล boundary, optional field, เงื่อนไขพิเศษ |

> **หมายเหตุ:** Exception scenarios (error 500,
> network timeout, system failure) อยู่นอกขอบเขต
> WLB26 E2E — ให้ Integration/Unit test รับผิดชอบ

---

## Scenario Groups ที่ WLB กำหนด

```
Business Process Test Scenarios
│
├── Success      ← UI + API (WLB26)
├── Alternative  ← API เท่านั้น (WLB26)
├── Exception    ← นอกขอบเขต WLB26 E2E
└── Chaos        ← นอกขอบเขต WLB26 E2E
```

---

## Policy ที่ห้ามทำ (Non-negotiable)

```
ห้าม: เขียน UI test สำหรับ Alternative scenarios
ห้าม: เขียน UI test สำหรับ Exception scenarios
ห้าม: ละเว้น Alternative scenarios ใน API test
ห้าม: เขียน test โดยไม่อ้างอิง Business Condition จริง
```

---

## สรุป

| Layer | Scenario | Tool |
|-------|---------|------|
| Web UI | Success เท่านั้น | Playwright (UI) |
| API | Success + Alternative | Playwright (request context) |
| Unit / Integration | Exception, Error, Chaos | Jest / เครื่องมือตาม tech stack |

---

## อ่านต่อ

- ถัดไป: [ch-0.3 — Repo Structure](ch-0.3-repo-structure.md)
- อ้างอิง: Mike Cohn — Succeeding with Agile (2009)
