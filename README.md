# WLB26: Playwright Playbook

**We Love Bug — คู่มือการเขียน Playwright สำหรับ E2E Business Process Test**

> เอกสารนี้เป็น **Training Reference** สำหรับใช้ประกอบการฝึกอบรมภายในองค์กร
> และ Workshop ต่าง ๆ ของ We Love Bug เท่านั้น

---

## WLB26 คืออะไร

WLB26 ย่อมาจาก **We Love Bug 2026** — เป็นชื่อ version ของเอกสาร กรอบการทำงาน
และกระบวนการทำงานของ We Love Bug ในปี 2026

เอกสารชุดนี้จะปรับ version ตามปีที่ใช้งาน เช่น WLB27 ในปี 2027 เป็นต้น

---

## จุดประสงค์ของ Playbook นี้

| วัตถุประสงค์ | รายละเอียด |
|-------------|-----------|
| ฝึกอบรมพนักงาน | ใช้เป็น reference ประกอบการฝึกภายในองค์กร |
| คู่มือการทำงาน | พนักงานใช้อ้างอิงในการเขียน Playwright จริง |
| Public Workshop | ใช้ประกอบการสอน workshop สาธารณะ |
| Private Workshop | ใช้ประกอบการสอน workshop ให้ลูกค้า |

---

## ข้อกำหนดของ WLB (Non-negotiable)

1. Test Source Code ต้องบำรุงรักษาง่าย แก้ไขได้ง่าย (Maintainability)
2. Test Source Code ต้องอ่านเข้าใจได้ (Readability)
3. Test Source Code ต้องให้ AI ช่วยปรับแก้ได้ โดยมี Human in the Loop

---

## Playbook นี้อยู่ที่ไหนใน sck-online-store

```
sck-online-store/
└── atdd/
    ├── ui/          ← Robot Framework (production)
    ├── api/         ← Newman (production)
    └── playwright/  ← Playwright (training only)  ← คุณอยู่ที่นี่
```

> **สำคัญ:** folder `playwright/` นี้มีไว้สำหรับ **ฝึกเท่านั้น**
> ไม่ได้รันใน CI pipeline หลัก และไม่ได้ replace Robot Framework หรือ Newman

---

## คุณเป็น Level ไหน? เริ่มที่นี่

| Level | Profile | เริ่มต้นที่ |
|-------|---------|-----------|
| **Level 1** | ไม่มีประสบการณ์ Playwright | [Part 0](docs/part-0-foundation/README.md) → [Part 1](docs/part-1-core-playwright/README.md) |
| **Level 2** | 2–6 เดือน — เขียนได้แต่ยัง flat structure | [Part 0](docs/part-0-foundation/README.md) → [Part 2](docs/part-2-working-standard/README.md) |
| **Level 3** | 6–12 เดือน — รู้ POM แต่ยังไม่ scale ได้ | [Part 0](docs/part-0-foundation/README.md) → [Part 3](docs/part-3-scalable-architecture/README.md) |

> **ทุก Level ต้องอ่าน Part 0 ก่อนเสมอ — ไม่มีข้อยกเว้น**

---

## โครงสร้าง Playbook

| Part | เนื้อหา | Level |
|------|---------|-------|
| [Part 0 — Foundation](docs/part-0-foundation/README.md) | WLB Philosophy, Policy, Repo Structure, Naming Convention | ทุก Level |
| [Part 1 — Core Playwright](docs/part-1-core-playwright/README.md) | Setup, First UI Test, First API Test, Run & Report | Level 1 |
| [Part 2 — Working Standard](docs/part-2-working-standard/README.md) | Page Object Model, Fixtures, Alternative Scenarios, Test Data | Level 2 |
| [Part 3 — Scalable Architecture](docs/part-3-scalable-architecture/README.md) | Component Object, Types, Multi-env Config, Reporting | Level 3 |
| [Part 4 — AI-Assisted Workflow](docs/part-4-ai-workflow/README.md) | Prompt Patterns, Human-in-the-Loop Framework | ทุก Level |
| [Appendix](docs/appendix/README.md) | Naming, Cheatsheet, Commit Guide, PR Checklist, Prompts, Glossary | อ้างอิงประจำวัน |

---

## WLB26 Policy (สรุปย่อ)

อ่านฉบับเต็มที่ [ch-0.2 — WLB26 Policy](docs/part-0-foundation/ch-0.2-wlb26-policy.md)

```
E2E Business Process Test
├── Web UI  → Success scenarios เท่านั้น
└── API     → Success + Alternative scenarios
```

อ้างอิง: Testing Pyramid — Mike Cohn

---

## โครงสร้าง folder ภายใน atdd/playwright/

```
atdd/playwright/
├── README.md                  ← ไฟล์นี้
├── playwright.config.ts       ← config หลัก
├── package.json               ← dependencies แยกจาก repo หลัก
│
├── tests/
│   ├── ui/                    ← UI tests (Success scenarios)
│   └── api/                   ← API tests (Success + Alternative)
│
├── pages/                     ← Page Object Model
├── components/                ← Component Objects
├── fixtures/                  ← test.extend() และ auth setup
├── test-data/
│   └── factories/             ← Data factory functions
├── types/                     ← TypeScript interfaces
├── utils/
│   ├── api/                   ← API client wrappers
│   └── helpers/               ← Utility functions
└── config/                    ← Multi-environment config
```

---

## Version History

| Version | ปี | หมายเหตุ |
|---------|-----|---------|
| WLB26 v1.0.0 | 2026 | Initial release |

---

*จัดทำโดย We Love Bug Co., Ltd.*
