# Contributing to WLB26: Playwright Playbook

> **License:** เอกสารนี้อยู่ภายใต้ CC BY-NC-ND 4.0
> อ่านรายละเอียดที่ [LICENSE](LICENSE)

---

## ใครสามารถ Contribute ได้บ้าง

| ผู้ Contribute | สิ่งที่ทำได้ |
|---------------|------------|
| พนักงาน WLB | เพิ่ม chapter, แก้ไข content, เพิ่ม code example |
| Tech Lead WLB | Review และ approve PR |
| Managing Director | กำหนด policy, approve การเปลี่ยนแปลง Part 0 |

---

## Branch Strategy

```
main                      ← published, stable (protected — merge via PR เท่านั้น)
draft                     ← รวม chapter ที่กำลังเขียน
feature/partX-chY.Z-slug  ← งานแต่ละ chapter
```

**ตัวอย่างชื่อ branch:**
```
feature/part0-ch0.2-wlb26-policy
feature/part1-ch1.2-first-ui-test
fix/appendix-a-naming-typo
```

---

## Commit Message Convention (WLB26)

```
[Created]: สร้างไฟล์ใหม่ เช่น สร้างไฟล์ ch-1.2-first-ui-test.md
[Added]:   เพิ่ม section หรือ code example ใหม่ใน chapter ที่มีอยู่
[Edited]:  แก้ไข content ที่มีอยู่แล้ว
[Fixed]:   แก้ typo / broken link / code ที่ run ไม่ได้
[Updated]: อัปเดตเนื่องจาก Playwright version ใหม่ หรือ WLB policy เปลี่ยน
```

---

## Definition of Done (ทุก Chapter)

Chapter จะ merge ลง main ได้ต่อเมื่อผ่านทุกข้อต่อไปนี้:

- [ ] เขียนครบตาม Markdown Template มาตรฐาน
- [ ] Code example ทุกตัว run ได้จริง
- [ ] ภาษาถูกต้อง — คำอธิบายเป็นภาษาไทย, technical terms เป็นภาษาอังกฤษ
- [ ] Reviewer อย่างน้อย 1 คน approve
- [ ] ไม่มี broken link

---

## ภาษาที่ใช้

| ส่วน | ภาษา |
|------|------|
| คำอธิบาย, บริบท, สรุป | ภาษาไทย |
| Technical terms | ภาษาอังกฤษ (ห้ามแปล) |
| Code | ภาษาอังกฤษทั้งหมด |
| Comment ใน code | ภาษาไทย (อธิบาย "why") |

**Technical terms ที่ห้ามแปล:**
Fixture, Page Object, Locator, Assertion, Selector,
Playwright, TypeScript, Factory, Interface, Config,
Commit, Branch, Pipeline, Sprint, Repository

---

## Markdown Template มาตรฐาน

ทุก chapter ต้องมีโครงสร้างนี้:

```markdown
# ch-X.Y — ชื่อ Chapter

> **ระดับ:** Level 1 / Level 2 / Level 3 / ทุก Level
> **เวลาอ่าน:** ~XX นาที
> **เวลา Lab:** ~XX นาที

---

## วัตถุประสงค์
## บริบท
## แนวคิดหลัก
## ตัวอย่าง
## Lab
## สรุป
## อ่านต่อ
```

---

## ติดต่อ

มีคำถามเรื่อง content → เปิด GitHub Issue
tag `@managing-director` สำหรับเรื่อง policy
tag `@tech-lead` สำหรับเรื่อง technical content

---

*We Love Bug Co., Ltd. — WLB26*
