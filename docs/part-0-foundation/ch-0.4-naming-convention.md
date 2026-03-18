# ch-0.4 — Naming Convention (WLB26)

> **ระดับ:** ทุก Level
> **เวลาอ่าน:** ~15 นาที
> **เวลา Lab:** ไม่มี — ใช้เป็น reference ระหว่างเขียน code

---

## วัตถุประสงค์

หลังจากอ่าน chapter นี้จบ คุณจะรู้:

- ตั้งชื่อ file, folder, test, function, variable
  ได้ตาม WLB26 standard
- เขียน commit message ได้ตาม WLB26 convention
- ทำไม convention นี้ถึงทำให้ AI ช่วยแก้ code
  ได้ง่ายขึ้น

---

## ทำไม Naming Convention ถึงสำคัญ

Convention ที่ดีทำให้:

1. ทีมทุกคนหาไฟล์ที่ต้องการได้ทันที โดยไม่ต้องถาม
2. AI อ่าน codebase แล้วเข้าใจ context ได้เลย โดยไม่ต้องอธิบายเพิ่ม
3. Code review เร็วขึ้น เพราะไม่ต้องเถียงเรื่องชื่อ

---

## File Naming

| ประเภทไฟล์ | รูปแบบ | ตัวอย่าง |
|-----------|--------|---------|
| Test spec | `kebab-case.spec.ts` | `shopping-cart.spec.ts` |
| Page Object | `PascalCase.ts` | `ShoppingCartPage.ts` |
| Base Page | `BasePage.ts` | `BasePage.ts` |
| Component Object | `PascalCaseComponent.ts` | `TableComponent.ts` |
| Fixture | `kebab-case.ts` | `test-fixtures.ts` |
| Auth setup | `kebab-case.setup.ts` | `auth.setup.ts` |
| Factory | `kebab-case.factory.ts` | `cart.factory.ts` |
| Type / Interface | `kebab-case.types.ts` | `cart.types.ts` |
| Helper | `kebab-case.helper.ts` | `date.helper.ts` |
| API Client | `PascalCase.ts` | `ApiClient.ts` |
| Config | `playwright.env.ts` | `playwright.staging.ts` |

---

## Folder Naming

ใช้ตัวพิมพ์เล็กทั้งหมด คั่นด้วย hyphen:

```
tests/
├── ui/
└── api/

pages/
components/
fixtures/
test-data/
└── factories/
types/
utils/
├── api/
└── helpers/
config/
```

---

## Test Naming

### describe block — ชื่อ Business Process

```typescript
describe('Shopping Cart', () => { ... })
describe('User Authentication', () => { ... })
describe('Order Management', () => { ... })
```

### nested describe — ชื่อ Scenario Group

```typescript
describe('Shopping Cart', () => {

  describe('Success scenarios', () => { ... })

  describe('Alternative scenarios', () => { ... })

})
```

### test / it — อธิบายเหตุการณ์จากมุมมองผู้ใช้

```typescript
// UI test — ภาษาไทย, มุมมองผู้ใช้
test('ผู้ใช้สามารถเพิ่มสินค้าลงตะกร้าได้', ...)
test('ผู้ใช้สามารถดูราคารวมที่ถูกต้องได้', ...)

// API test — ระบุ method + endpoint + scenario
test('POST /api/cart ด้วยข้อมูลถูกต้อง' +
     ' ต้องได้รับ status 200', ...)
test('POST /api/cart เมื่อ quantity เกิน stock' +
     ' ต้องได้รับ status 400', ...)
```

---

## Function Naming

```typescript
// Page Object methods: กริยา + นาม (camelCase)
async addItemToCart(itemName: string): Promise<void>
async proceedToCheckout(): Promise<void>
async assertOrderConfirmation(): Promise<void>
async getCartTotal(): Promise<string>

// Factory functions: create + ชื่อ Entity
function createUser(overrides?: Partial<User>): User
function createCartItem(overrides?: Partial<CartItem>): CartItem

// Helper functions: กริยา + บริบท
function formatThaiDate(date: Date): string
function generateUniqueEmail(): string
function waitForNetworkIdle(page: Page): Promise<void>
```

---

## Variable Naming

```typescript
// camelCase — ตัวแปรทั่วไป
const cartPage = new CartPage(page)
const testUser = createUser({ role: 'customer' })
const response = await request.post('/api/cart')

// UPPER_SNAKE_CASE — constant
const BASE_URL = process.env.BASE_URL
const DEFAULT_TIMEOUT = 30_000
const MAX_RETRY = 3

// ลงท้ายด้วย List — ตัวแปรที่เก็บ array
const productList = await cartPage.getProducts()
const orderList = await apiClient.getOrders()
const errorMessageList = await page.getErrors()
```

---

## Commit Message Convention (WLB26)

```
[Added]:   เพิ่ม test case, method, หรือ section ใหม่
[Edited]:  แก้ไข content หรือ code ที่มีอยู่แล้ว
[Fixed]:   แก้ bug, typo, broken link, หรือ flaky test
[Updated]: อัปเดตเนื่องจาก version หรือ policy เปลี่ยน
```

**ตัวอย่าง commit messages:**

```
[Created]: สร้างไฟล์ shopping-cart.spec.ts สำหรับ UI Success scenarios
[Added]:   เพิ่ม Alternative scenarios describe block ใน shopping-cart API test
[Edited]:  แก้ไข locator ของ checkout button ใน ShoppingCartPage.ts
[Fixed]:   แก้ flaky test ใน shopping-cart.spec.ts เนื่องจาก timing issue ที่ add-to-cart button
[Updated]: อัปเดต baseURL ให้รับค่าจาก environment variable แทน hardcode
```

---

## สิ่งที่ห้ามทำ

```
ห้าม: ใช้ภาษาไทยในชื่อ file, folder, function, variable
ห้าม: ใช้ชื่อย่อที่ไม่สื่อความหมาย เช่น pg, tp, fn
ห้าม: Hardcode URL, credential, หรือ test data ใน code
ห้าม: ใช้ชื่อ test แบบ generic เช่น "test1", "check"
ห้าม: เขียน commit message โดยไม่มี tag WLB26
```

---

## สรุป Quick Reference

| สิ่งที่ตั้งชื่อ | รูปแบบ |
|---------------|--------|
| File (spec) | `kebab-case.spec.ts` |
| File (page) | `PascalCase.ts` |
| File (factory) | `kebab-case.factory.ts` |
| Folder | `kebab-case` |
| describe | ชื่อ Business Process (EN) |
| test (UI) | มุมมองผู้ใช้ (TH) |
| test (API) | method + endpoint + scenario (EN) |
| function | `camelCase` กริยา + นาม |
| constant | `UPPER_SNAKE_CASE` |
| list variable | ลงท้ายด้วย `List` |
| commit | `[Tag]: รายละเอียด (TH)` |

---

## อ่านต่อ

จบ Part 0 แล้ว เลือก Part ตาม Level ของคุณ:

- Level 1 →
  [Part 1 — Core Playwright](../part-1-core-playwright/README.md)
- Level 2 →
  [Part 2 — Working Standard](../part-2-working-standard/README.md)
- Level 3 →
  [Part 3 — Scalable Architecture](../part-3-scalable-architecture/README.md)
