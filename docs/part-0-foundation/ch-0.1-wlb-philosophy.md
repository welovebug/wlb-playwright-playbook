# ch-0.1 — WLB Testing Philosophy

> **ระดับ:** ทุก Level
> **เวลาอ่าน:** ~15 นาที
> **เวลา Lab:** ไม่มี — chapter นี้คือ context สำหรับทุกอย่างที่ตามมา

---

## วัตถุประสงค์

หลังจากอ่าน chapter นี้จบ คุณจะเข้าใจ:

- ทำไม WLB ถึงใช้แนวคิด Whole-team Quality ไม่ใช่ QA-only testing
- Agile Testing Quadrant คืออะไร และ Playwright อยู่ในส่วนไหน
- ทำไม Automation ไม่ใช่คำตอบสำหรับทุกปัญหา

---

## Whole-Team Quality

WLB ยึดหลักการจาก Janet Gregory และ Lisa Crispin
(Agile Testing, 2009) ว่า:

> "Quality is the responsibility of the whole team,
> not just the testers."

ในทางปฏิบัติหมายความว่า:

| บทบาท | ความรับผิดชอบด้าน Quality |
|-------|--------------------------|
| Developer | เขียน Unit Test และ Component Test |
| QA | ออกแบบ Test Scenario และ E2E Test |
| BA / Product Owner | กำหนด Acceptance Criteria ที่ชัดเจน |
| ทุกคนในทีม | รับผิดชอบต่อ Quality ของ product ร่วมกัน |

**Playwright test ที่ WLB เขียนคือส่วนหนึ่งของ
Whole-team effort** — ไม่ใช่งานของ QA คนเดียว

---

## Agile Testing Quadrant

```
                Business-facing
                      │
          Q2           │           Q1
 Feature Testing  ←───┤───→  Functional Tests
 Story Tests           │         Unit, Integration
 Exploratory           │
                       │
──────────────────────────────────────────────────
 Supporting team       │      Critique product
          Q4           │           Q3
   Performance    ←───┤───→       UAT
     Security          │        Usability
       Load            │
                       │
                Technology-facing
```

**Playwright ใน WLB อยู่ใน Q2** —
Business-facing, Supporting team:

- E2E Business Process Test ผ่าน Web UI → Q2
- E2E Business Process Test ผ่าน API → Q2 (เชื่อม Q1)

---

## ทำไม Automation ไม่ใช่ทุกอย่าง

Playwright ช่วยได้ดีในบางเรื่อง แต่ไม่ใช่ทุกเรื่อง:

| ช่วยได้ดี | ช่วยได้บ้าง | ช่วยไม่ได้ |
|-----------|------------|-----------|
| Regression สำหรับ known scenarios | Edge case ที่คาดได้ล่วงหน้า | Exploratory testing |
| Business process สำคัญที่ทำซ้ำทุก sprint | Visual appearance | Usability evaluation |
| API contract verification | Performance baseline | User emotion / experience |

**กฎของ WLB — เลือก Automate เฉพาะ test ที่:**

1. ทำซ้ำบ่อย (ทุก sprint หรือทุก deploy)
2. มี expected result ที่ชัดเจน ไม่ต้อง interpret
3. Cost ของ automation น้อยกว่า cost ของ
   manual testing ใน 3 sprint แรก

---

## สรุป

| ทำ | ไม่ทำ |
|---|---|
| เขียน test ที่ทีมทั้งหมด maintain ได้ | เขียน test ที่มีแค่ QA เท่านั้นที่แก้ได้ |
| Automate ที่ business กำหนดความสำคัญ | Automate ทุกอย่างเพื่อให้ได้ % coverage สูง |
| ยืดหยุ่นตาม business change | ยึดติดกับ implementation detail |

---

## อ่านต่อ

- ถัดไป: [ch-0.2 — WLB26 Policy](ch-0.2-wlb26-policy.md)
- อ้างอิง: Janet Gregory & Lisa Crispin —
  Agile Testing (2009), More Agile Testing (2014)
