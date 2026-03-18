# ch-0.3 — Repo Structure

> **ระดับ:** ทุก Level
> **เวลาอ่าน:** ~15 นาที
> **เวลา Lab:** ไม่มี

---

## วัตถุประสงค์

หลังจากอ่าน chapter นี้จบ คุณจะเข้าใจ:

- ทำไม WLB เก็บ test code ไว้ใน repo เดียวกับ production code
- โครงสร้าง `atdd/playwright/` ที่ WLB กำหนด
- ความแตกต่างระหว่าง folder `playwright/` กับ `ui/` และ `api/`

---

## โครงสร้าง atdd/ ใน sck-online-store

```
sck-online-store/
└── atdd/
    ├── ui/          ← Robot Framework
    │                  Production acceptance test
    │                  Success scenarios (UI)
    │
    ├── api/         ← Newman / Postman Collection
    │                  Production acceptance test
    │                  Success + Alternative scenarios (API)
    │
    └── playwright/  ← Playwright
                       Training only
                       ไม่รันใน CI pipeline หลัก
```

---

## ทำไมต้อง Mono-repo?

WLB ใช้ **Mono-repo strategy** —
test code อยู่ใน repo เดียวกับ production code
เพราะ:

| เหตุผล | รายละเอียด |
|--------|-----------|
| Whole-team ownership | Developer เห็น test และ code ใน PR เดียวกัน |
| Fast feedback | เมื่อ code เปลี่ยน test เปลี่ยนพร้อมกันทันที |
| Single CI pipeline | Jenkinsfile เดียวรัน test ทั้งหมด |
| Shared convention | Naming convention เดียวกันทั้ง repo |

---

## atdd/playwright/ คืออะไร

```
จุดประสงค์: Training Only
ไม่ใช่:     Production test
ไม่รันใน:   CI pipeline หลัก
ไม่ replace: Robot Framework หรือ Newman
```

folder นี้มีไว้สำหรับ:

- ฝึกอบรมพนักงานภายในองค์กร
- ใช้ใน Public Workshop และ Private Workshop
- เป็น reference การเขียน Playwright ตาม WLB standard

---

## โครงสร้างภายใน atdd/playwright/

```
atdd/playwright/
│
├── playwright.config.ts       ← config หลัก
├── package.json               ← dependencies แยกจาก repo หลัก
│
├── tests/
│   ├── ui/                    ← UI tests
│   │   └── *.spec.ts            Success scenarios เท่านั้น
│   │
│   └── api/                   ← API tests
│       └── *.spec.ts            Success + Alternative scenarios
│
├── pages/                     ← Page Object Model
│   ├── BasePage.ts              base class ที่ทุก Page สืบทอด
│   └── [PageName]Page.ts        1 file ต่อ 1 page
│
├── components/                ← Component Objects
│   └── [Name]Component.ts       UI components ที่ใช้ซ้ำข้าม page
│
├── fixtures/                  ← Reusable setup
│   ├── test-fixtures.ts         test.extend() definitions
│   └── auth.setup.ts            authentication state
│
├── test-data/
│   └── factories/             ← Data factory functions
│       └── *.factory.ts         สร้าง test data แบบ dynamic
│
├── types/                     ← TypeScript interfaces
│   └── *.types.ts               shared types ทั้ง project
│
├── utils/
│   ├── api/                   ← API client wrappers
│   │   └── ApiClient.ts
│   └── helpers/               ← Utility functions
│       └── *.helper.ts
│
└── config/                    ← Multi-environment config
    ├── playwright.base.ts       base configuration
    └── playwright.staging.ts    environment override
```

---

## package.json แยกทำไม?

`atdd/playwright/package.json` แยกออกจาก
`store-web/package.json` เพราะ:

```
store-web/package.json          ← dependencies ของ frontend
atdd/playwright/package.json    ← dependencies ของ test เท่านั้น
```

ทำให้:

- ติดตั้ง Playwright ได้โดยไม่กระทบ production dependencies
- อัปเดต Playwright version ได้อิสระ
- `cd atdd/playwright && npm install` ทำได้ทันที

---

## สรุป

| folder | จุดประสงค์ | รันใน CI |
|--------|-----------|---------|
| `atdd/ui/` | Production acceptance test (UI) | ใช่ |
| `atdd/api/` | Production acceptance test (API) | ใช่ |
| `atdd/playwright/` | Training only | ไม่ |

---

## อ่านต่อ

- ถัดไป: [ch-0.4 — Naming Convention](ch-0.4-naming-convention.md)
