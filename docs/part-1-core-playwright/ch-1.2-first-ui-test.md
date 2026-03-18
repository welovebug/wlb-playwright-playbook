# ch-1.2 — First UI Test: Success Scenario

> **ระดับ:** Level 1
> **เวลาอ่าน:** ~20 นาที | **เวลา Lab:** ~30 นาที
> **Repo อ้างอิง:** `sck-online-store/atdd/playwright/tests/ui/`

---

## วัตถุประสงค์

หลังจากทำ Lab นี้จบ คุณจะ:

- เขียน UI test สำหรับ Success scenario
  ตาม WLB26 policy ได้
- เลือก Locator strategy ที่ถูกต้องได้
- เขียน Assertion ที่สื่อ business intent ได้
- ใช้ AAA pattern ได้อย่างถูกต้อง

---

## WLB Policy ที่ต้องจำ

```
UI test ครอบคลุมเฉพาะ Success scenarios เท่านั้น
```

---

## Locator Strategy ของ WLB

เลือก Locator ตามลำดับความสำคัญนี้:

```
ลำดับที่ 1: getByRole()    ← ดีที่สุด
ลำดับที่ 2: getByTestId()  ← ดี
ลำดับที่ 3: getByText()    ← ใช้ได้
ลำดับที่ 4: locator('css') ← ใช้น้อยที่สุด
```

**ทำไมต้องเรียงลำดับแบบนี้:**

| Locator | เหตุผล |
|---------|--------|
| `getByRole()` | อ้าง ARIA role — ไม่ขึ้นกับ HTML structure |
| `getByTestId()` | อ้าง `data-testid` — stable, ไม่เปลี่ยนตาม UI |
| `getByText()` | อ้าง text — เปลี่ยนเมื่อแปลภาษา |
| `locator('css')` | ขึ้นกับ DOM structure — brittle ที่สุด |

---

## AAA Pattern

WLB ใช้ **Arrange-Act-Assert** ใน test ทุกตัว:

```typescript
test('ชื่อ test', async ({ page }) => {

  // Arrange — เตรียม state เริ่มต้น
  await page.goto('/')

  // Act — ทำสิ่งที่ต้องการทดสอบ
  await page.getByTestId('submit-btn').click()

  // Assert — ตรวจสอบผลลัพธ์ที่คาดหวัง
  await expect(page).toHaveURL('/confirmation')

})
```

---

## ตัวอย่าง: UI Test — Success Scenario

### ก่อน (ไม่ตรง WLB standard)

```typescript
// ปัญหา 1: URL hardcode
// ปัญหา 2: CSS selector brittle
// ปัญหา 3: test name ไม่สื่อ business intent
// ปัญหา 4: ไม่มี AAA pattern

test('test1', async ({ page }) => {
  await page.goto('http://localhost:8080')
  await page.click('.product:first-child')
  await page.click('#add-to-cart')
  await page.click('a[href="/cart"]')
  await expect(
    page.locator('.cart-item')
  ).toBeVisible()
})
```

### หลัง (WLB26 Standard)

```typescript
import { test, expect } from '@playwright/test'

test.describe('Shopping Cart', () => {

  test.describe('Success scenarios', () => {

    test('ผู้ใช้สามารถเพิ่มสินค้าลงตะกร้าได้',
      async ({ page }) => {

      // Arrange — เริ่มต้นที่หน้า product list
      await page.goto('/')

      // Act — เลือกสินค้าและเพิ่มลงตะกร้า
      await page.getByTestId('product-item')
        .first()
        .click()
      await page.getByTestId('add-to-cart').click()

      // Assert — ตะกร้าต้องแสดงสินค้าที่เพิ่มไป
      await page.goto('/cart')
      await expect(
        page.getByTestId('cart-item')
      ).toBeVisible()

    })

    test('ผู้ใช้สามารถดูราคารวมในตะกร้าได้',
      async ({ page }) => {

      // Arrange
      await page.goto('/')
      await page.getByTestId('product-item')
        .first()
        .click()
      await page.getByTestId('add-to-cart').click()

      // Act
      await page.goto('/cart')

      // Assert — ราคารวมต้องแสดงและไม่เป็น 0
      const totalAmount =
        page.getByTestId('total-amount')
      await expect(totalAmount).toBeVisible()
      await expect(totalAmount).not.toHaveText('0')

    })

  })

})
```

---

## Assertion ที่ใช้บ่อย

```typescript
// ตรวจสอบว่า element แสดงอยู่
await expect(locator).toBeVisible()

// ตรวจสอบ text
await expect(locator).toHaveText('ข้อความที่คาดหวัง')

// ตรวจสอบว่าไม่มี text นี้
await expect(locator).not.toHaveText('0')

// ตรวจสอบ URL
await expect(page).toHaveURL('/cart')

// ตรวจสอบว่า element มี attribute
await expect(locator).toHaveAttribute(
  'data-status', 'active'
)

// ตรวจสอบจำนวน element
await expect(locator).toHaveCount(3)
```

---

## Lab

**โจทย์:** เขียน UI test สำหรับ
`sck-online-store` อย่างน้อย 2 test

**ขั้นตอน:**

1. เปิด `sck-online-store` ใน browser
   ที่ `http://localhost:8080`
2. สังเกต `data-testid` หรือ `id`
   ของ element ที่ต้องการใช้
3. สร้างไฟล์
   `atdd/playwright/tests/ui/shopping-cart.spec.ts`
4. เขียน test ตาม WLB26 standard

**เกณฑ์สำเร็จ:**

- [ ] Test name เป็นภาษาไทย
      อธิบาย business intent ชัดเจน
- [ ] ใช้ `getByTestId()` หรือ `getByRole()`
      ไม่ใช้ CSS selector
- [ ] มี comment AAA ครบทุก test
- [ ] อยู่ใน `describe('Success scenarios')`
- [ ] `npx playwright test --project=ui` ผ่าน

---

## สรุป

| ทำ | ไม่ทำ |
|---|---|
| Test name ภาษาไทย อธิบาย business scenario | Test name generic เช่น "test1" |
| ใช้ `getByTestId()` เป็นอันดับแรก | ใช้ CSS selector |
| ใส่ comment AAA ทุก test | เขียน code ต่อเนื่องไม่มี structure |
| Success scenarios เท่านั้นใน UI test | เขียน error case ใน UI test |

---

## อ่านต่อ

- ถัดไป:
  [ch-1.3 — First API Test](ch-1.3-first-api-test.md)
