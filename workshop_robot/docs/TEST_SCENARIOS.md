# 📋 Test Scenarios สำหรับ Workshop

> **5 Test Scenarios หลัก** สำหรับระบบ Setup Location (Master Data)

---

## 🎯 ข้อมูลระบบที่ทดสอบ

- **ระบบ:** Master Data - Setup Location
- **URL:** https://qaqc.mangoanywhere.com/production.anywhere/page/master/v_mas_bd_mas500
- **Login URL:** https://qaqc.mangoanywhere.com/production.anywhere/page/authentication/login/
- **ข้อมูล Login:**
  - Company: Analyze_Con (MGC)
  - Username: AIMANGO
  - Password: 1234

---

## 📝 Test Scenarios

### SL01: เพิ่ม Location ใหม่พร้อม Active status

**Test Scenario:**  
เพิ่ม Location ใหม่โดยกรอกข้อมูลครบและเลือก Status เป็น Active

**Pre-condition (เงื่อนไขเบื้องต้น):**  
ผู้ใช้ Login เข้าระบบแล้วอยู่ที่หน้า "Setup Location" และ default status เป็น "Active"

**Test Steps (ขั้นตอนทดสอบ):**
1. คลิกปุ่ม "New Document"
2. กรอกข้อมูลทุก field
3. คลิกปุ่ม "Save Document"

**Test Data (ข้อมูลทดสอบ):**
- Location Code: `test1`
- Location Name: `Pool Villa HuaHin`
- Remark: `Near Beach`
- Status: `Active`

**Expected Result (ผลลัพธ์ที่คาดหวัง):**  
ระบบแสดงข้อความ "Your location has been saved successfully." และแสดง Location ใหม่พร้อมเครื่องหมายถูก (✓) ที่คอลัมน์ "Active"

**Remark:** Valid case (กรณีปกติ)

---

### SL02: เพิ่ม Location โดยไม่กรอก "Location Code"

**Test Scenario:**  
เพิ่ม Location ใหม่โดยไม่กรอก "Location Code" แล้วกด Save

**Pre-condition (เงื่อนไขเบื้องต้น):**  
อยู่ที่หน้า Setup Location

**Test Steps (ขั้นตอนทดสอบ):**
1. คลิกปุ่ม "New Document"
2. ไม่กรอก "Location Code" (ปล่อยว่าง)
3. คลิกปุ่ม "Save Document"

**Test Data (ข้อมูลทดสอบ):**
- Location Code: `-` (ไม่กรอก)
- Location Name: `-`
- Remark: `-`
- Status: `-`

**Expected Result (ผลลัพธ์ที่คาดหวัง):**  
ระบบแสดงข้อความเตือน "คำเตือน : Location is null (Location code ห้ามเป็นค่าว่าง)"

**Remark:** Invalid case (กรณีผิดปกติ - ทดสอบ validation)

---

### SL03: เพิ่ม Location โดยใช้ "Location Code" ซ้ำ

**Test Scenario:**  
เพิ่ม Location ใหม่โดยใช้ "Location Code" ที่มีอยู่แล้วในระบบ

**Pre-condition (เงื่อนไขเบื้องต้น):**  
มี Location อยู่ในระบบอย่างน้อย 1 รายการ

**Test Steps (ขั้นตอนทดสอบ):**
1. คลิกปุ่ม "New Document"
2. กรอก "Location Code" ที่ซ้ำกับรายการที่มีอยู่แล้ว
3. คลิกปุ่ม "Save Document"

**Test Data (ข้อมูลทดสอบ):**
- Location Code: `test1` (ซ้ำกับที่มีอยู่)
- Location Name: `-`
- Remark: `-`
- Status: `-`

**Expected Result (ผลลัพธ์ที่คาดหวัง):**  
ระบบแสดงข้อความเตือน "Location Code ถูกใช้งานไปแล้ว"

**Remark:** Invalid case (กรณีผิดปกติ - ทดสอบ duplicate)

---

### SL04: แก้ไขข้อมูล Location

**Test Scenario:**  
แก้ไขรายละเอียด Location ที่มีอยู่

**Pre-condition (เงื่อนไขเบื้องต้น):**  
มี Location อยู่ในระบบอย่างน้อย 1 รายการ

**Test Steps (ขั้นตอนทดสอบ):**
1. คลิกปุ่ม Edit
2. แก้ไข Location Name
3. เพิ่ม Remark
4. คลิกปุ่ม "Save Document"

**Test Data (ข้อมูลทดสอบ):**
- Location Code: `test2` (ไม่สามารถแก้ไขได้)
- Location Name: `-` (แก้ไขเป็นชื่อใหม่)
- Remark: `City View` (เพิ่มหมายเหตุ)

**Expected Result (ผลลัพธ์ที่คาดหวัง):**  
ระบบแสดงข้อความ "Your location has been saved successfully." และแสดงชื่อผู้แก้ไขในคอลัมน์ Edit By พร้อมวันที่แก้ไขในคอลัมน์ Edit Date

**Remark:** Valid case (กรณีปกติ)

---

### SL05: ลบ Location

**Test Scenario:**  
ลบ Location ออกจากระบบ

**Pre-condition (เงื่อนไขเบื้องต้น):**  
มี Location อยู่ในระบบอย่างน้อย 1 รายการ

**Test Steps (ขั้นตอนทดสอบ):**
1. คลิกปุ่ม Delete
2. คลิกยืนยันการลบ (Confirm)

**Test Data (ข้อมูลทดสอบ):**  
ลบ Location Code: `test1`

**Expected Result (ผลลัพธ์ที่คาดหวัง):**  
ระบบแสดงข้อความ "Your location has been deleted successfully."

**Remark:** Valid case (กรณีปกติ)

---

## 📊 สรุป Test Coverage

| Test Case | Category | Type | Coverage |
|-----------|----------|------|----------|
| SL01 | CRUD - Create | Valid | เพิ่มข้อมูลครบทุก field พร้อม Active status |
| SL03 | Validation | Invalid | Required field - Location Code |
| SL04 | Validation | Invalid | Unique constraint - Duplicate Code |
| SL05 | CRUD - Update | Valid | แก้ไขข้อมูล Name และ Remark |
| SL07 | CRUD - Delete | Valid | ลบข้อมูล |

**Total:** 5 Test Cases  
**Valid Cases:** 3 | **Invalid Cases:** 2  
**Coverage:** CRUD Operations (3) + Validation (2)

---

## ⚠️ หมายเหตุสำหรับ Tester

### ข้อควรระวัง:
1. **Test Data:** ใช้ prefix `TC00X_` เพื่อแยกจาก production data
2. **Timing:** ใช้ `Sleep` หรือ `Wait` เมื่อรอ response จาก server
3. **Cleanup:** ลบ test data หลังรัน test เสร็จ (ถ้าเป็น production)
4. **Browser:** แนะนำใช้ Headless=False ขณะ debug

### Known Issues:
- หน้าจริงอาจไม่แสดง Alert/Success message แต่ข้อมูลบันทึกสำเร็จ
- Company dropdown เป็น Select2 ต้อง Click 2 ครั้ง
- Modal อาจมี animation delay 1-2 วินาที

---

---

## 🎓 แบบฝึกหัด: เขียน Test Scenarios เอง

> **คำแนะนำ:** ลองเขียน Test Scenarios ตามหัวข้อด้านล่าง โดยใช้ format เดียวกับตัวอย่างข้างต้น

### LS01 Test Scenario: Add new Location with Active status

**Test Scenario:**  
_[เขียนอธิบายว่าจะทดสอบอะไร]_

**Pre-condition (เงื่อนไขเบื้องต้น):**  
_[เขียนเงื่อนไขที่ต้องมีก่อนเริ่มทดสอบ]_

**Test Steps (ขั้นตอนทดสอบ):**
1. _[ขั้นตอนที่ 1]_
2. _[ขั้นตอนที่ 2]_
3. _[ขั้นตอนที่ 3]_

**Test Data (ข้อมูลทดสอบ):**
- Location Code: _[ระบุ code ที่จะใช้]_
- Location Name: _[ระบุชื่อ]_
- Remark: _[ระบุหมายเหตุ]_
- Status: _[ระบุ status]_

**Expected Result (ผลลัพธ์ที่คาดหวัง):**  
_[เขียนว่าคาดหวังให้ระบบทำอะไร]_

**Remark:** _[Valid/Invalid case และเหตุผล]_

---

## เขียน Test Scenarios เอง

### LS01 Test Scenario: Add new Location with Active status
### LS02 Test Scenario: Add new Location without "Location Code" and Save
### LS03 Test Scenario: Add new Location by new "Location Code" same with the remaining location code
### LS04 Test Scenario: Edit Location details
### LS05 Test Scenario: Delete Location

---

## 💡 เคล็ดลับในการเขียน Test Scenarios

### สิ่งที่ควรระบุ:
- **Test Scenario:** อธิบายสั้นๆ ว่าจะทดสอบอะไร
- **Pre-condition:** สิ่งที่ต้องเตรียมก่อนทดสอบ (Login แล้ว, มีข้อมูลอยู่แล้ว, etc.)
- **Test Steps:** ขั้นตอนการทำงานทีละ step
- **Test Data:** ข้อมูลที่จะใช้ทดสอบ (ระบุให้ชัดเจน)
- **Expected Result:** สิ่งที่คาดหวังว่าระบบจะทำ (ข้อความ, การแสดงผล, ข้อมูลที่บันทึก)
- **Remark:** Valid/Invalid case และอธิบายเพิ่มเติม

### คำถามที่ควรถามตัวเอง:
1. ผู้อื่นอ่านแล้วเข้าใจไหมว่าจะทดสอบอะไร?
2. ขั้นตอนละเอียดพอที่จะทำตามได้ไหม?
3. Test Data ชัดเจนไหม? (ไม่ใช่แค่ "-" หรือ "test")
4. Expected Result บอกได้ไหมว่าผ่านหรือไม่ผ่าน?

### ตัวอย่างที่ดี vs ไม่ดี:

❌ **ไม่ดี:**  
"ทดสอบเพิ่ม Location" (ไม่ชัดเจน)

✅ **ดี:**  
"เพิ่ม Location ใหม่โดยกรอกข้อมูลครบทุก field และเลือก Status เป็น Active"

---

**สร้างโดย:** QA Team  
**สำหรับ:** Workshop E2E Testing  
**อัพเดทล่าสุด:** November 26, 2025
