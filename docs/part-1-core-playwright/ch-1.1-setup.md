# ch-1.1 — Setup: ติดตั้ง Playwright

> **ระดับ:** Level 1
> **เวลาอ่าน:** ~15 นาที | **เวลา Lab:** ~20 นาที
> **Repo อ้างอิง:** `sck-online-store/atdd/playwright/`

---

## วัตถุประสงค์

หลังจากทำ Lab นี้จบ คุณจะ:

- ติดตั้ง Playwright ใน `atdd/playwright/` ได้
- มี `playwright.config.ts` พื้นฐานตาม WLB26 standard
- Run `npx playwright test --list` แล้วไม่ error

---

## ขั้นตอนการติดตั้ง

### ขั้นตอนที่ 1 — เข้าไปที่ folder playwright

```bash
cd sck-online-store/atdd/playwright
```

### ขั้นตอนที่ 2 — สร้าง package.json

```bash
npm init -y
```

### ขั้นตอนที่ 3 — ติดตั้ง Playwright

```bash
npm install --save-dev @playwright/test
npx playwright install chromium
```

### ขั้นตอนที่ 4 — สร้าง folder structure

```bash
mkdir -p tests/ui \
         tests/api \
         pages \
         components \
         fixtures \
         test-data/factories \
         types \
         utils/api \
         utils/helpers \
         config
```

### ขั้นตอนที่ 5 — สร้าง playwright.config.ts

สร้างไฟล์ `atdd/playwright/playwright.config.ts`
ด้วย content นี้:

```typescript
import { defineConfig, devices } from '@playwright/test'

export default defineConfig({
  // folder ที่เก็บ test files
  testDir: './tests',

  // รัน test แบบ sequential (ไม่ parallel)
  // เพื่อป้องกัน data conflict ระหว่าง test
  fullyParallel: false,

  // retry เฉพาะตอนรันใน CI เท่านั้น
  retries: process.env.CI ? 1 : 0,

  // จำนวน worker
  workers: process.env.CI ? 1 : undefined,

  // Reporter
  reporter: [
    ['html', { open: 'never' }],
    ['line'],
  ],

  use: {
    // URL หลัก — รับค่าจาก environment variable
    baseURL: process.env.BASE_URL || 'http://localhost:8080',

    // เก็บ trace เมื่อ test fail ครั้งแรก
    trace: 'on-first-retry',

    // screenshot เมื่อ test fail
    screenshot: 'only-on-failure',
  },

  projects: [
    // Auth setup — รันก่อน test อื่นทั้งหมด
    {
      name: 'setup',
      testMatch: /auth\.setup\.ts/,
    },

    // UI Tests — ใช้ Chromium
    {
      name: 'ui',
      testMatch: /tests\/ui\/.+\.spec\.ts/,
      dependencies: ['setup'],
      use: {
        ...devices['Desktop Chrome'],
        storageState: 'fixtures/.auth/user.json',
      },
    },

    // API Tests — ไม่ต้องใช้ browser
    {
      name: 'api',
      testMatch: /tests\/api\/.+\.spec\.ts/,
    },
  ],
})
```

### ขั้นตอนที่ 6 — สร้าง .gitignore

สร้างไฟล์ `atdd/playwright/.gitignore`
ด้วย content นี้:

```
node_modules/
playwright-report/
test-results/
fixtures/.auth/
```

### ขั้นตอนที่ 7 — ทดสอบว่า config ทำงาน

```bash
npx playwright test --list
```

ผลลัพธ์ที่ถูกต้อง:

```
No tests found
```

ไม่มี error = setup สำเร็จ

---

## โครงสร้างที่ได้หลัง setup เสร็จ

```
atdd/playwright/
├── playwright.config.ts
├── package.json
├── .gitignore
├── tests/
│   ├── ui/
│   └── api/
├── pages/
├── components/
├── fixtures/
├── test-data/
│   └── factories/
├── types/
├── utils/
│   ├── api/
│   └── helpers/
└── config/
```

---

## Lab

**โจทย์:** ติดตั้ง Playwright ใน
`sck-online-store/atdd/playwright/`
ตามขั้นตอนข้างต้น

**เกณฑ์สำเร็จ:**

- [ ] `npx playwright test --list` รันได้ไม่ error
- [ ] มี `playwright.config.ts` ใน `atdd/playwright/`
- [ ] Folder structure ครบตาม WLB26 standard
- [ ] `.gitignore` มี `node_modules/` และ
      `fixtures/.auth/`

---

## สรุป

| ทำ | ไม่ทำ |
|---|---|
| ติดตั้ง Playwright ใน `atdd/playwright/` แยก | ติดตั้งใน root ของ repo |
| รับ `baseURL` จาก environment variable | Hardcode URL ใน config |
| ตั้ง `retries: 1` ใน CI เท่านั้น | ตั้ง retry สูง ๆ เพื่อซ่อน flakiness |
| สร้าง `.gitignore` ให้ครบ | Commit `node_modules/` ขึ้น repo |

---

## อ่านต่อ

- ถัดไป: [ch-1.2 — First UI Test](ch-1.2-first-ui-test.md)
