# 🎯 Workshop Guide: E2E Testing สำหรับ Beginner

> **Workshop 1 ชั่วโมง: สอนสร้าง Test Scenario + Test Script ด้วย ChatGPT**  
> ตั้งแต่การติดตั้ง → สร้าง Scenario → สร้าง Script → รัน Test

---

## 📚 ภาพรวม Workshop

Workshop นี้สอน **E2E Testing จากศูนย์** โดยใช้ ChatGPT ช่วยสร้าง:
1. ✅ **Test Scenario** จาก Requirement Spec
2. ✅ **Test Script** ที่พร้อมรัน (มี Login flow)
3. ✅ **รัน Test** และดู Report

### เหมาะกับใครบ้าง?
- 👨‍💻 Tester มือใหม่ที่ไม่มีพื้นฐานโค้ด
- 🎯 QA ที่อยากเรียนรู้ Automation
- 🚀 คนที่อยากใช้ AI ช่วยเขียน Test

---

## ⏱️ กำหนดการ Workshop (60 นาที)

| เวลา | หัวข้อ | กิจกรรม |
|------|--------|---------|
| 0-10 นาที | เตรียมเครื่อง | ติดตั้ง VS Code, Python, Extensions |
| 10-20 นาที | สร้าง Test Scenario | ใช้ ChatGPT สร้าง Scenario จาก Requirement |
| 20-40 นาที | สร้าง Test Script | ใช้ ChatGPT สร้าง Robot Framework Script |
| 40-50 นาที | รัน Test | รัน Script และดู Report |
| 50-60 นาที | ถาม-ตอบ | แก้ไขปัญหา, ปรับแต่ง Test |

---

## 🎯 สิ่งที่จะได้เรียนรู้

✅ การติดตั้ง VS Code และ Extension  
✅ การสร้างโฟลเดอร์และไฟล์ใน VS Code  
✅ การใช้ ChatGPT สร้าง Test Scenario จาก Requirement Spec  
✅ การใช้ ChatGPT สร้าง Test Script (Robot Framework)  
✅ การรัน Test Script พร้อม Login flow  
✅ การดู Report และแก้ไข Test  

---

## 📋 ตัวอย่าง Requirement Spec (ที่ใช้ใน Workshop)

```
ระบบ: Master Data - Setup Location
URL: https://qaqc.mangoanywhere.com/production.anywhere/page/master/v_mas_bd_mas500
Login: https://qaqc.mangoanywhere.com/production.anywhere/page/authentication/login/

ข้อมูล Login:
- Company:  (เลือกอันแรกบนสุดจาก dropdown)
- Username: BM
- Password: 1

ฟังก์ชันที่ต้องทดสอบ:
1. เปิดหน้า Setup Location ได้
2. เพิ่ม Location ใหม่ได้ (กรอก Code, Name)
3. Validate required field (ไม่กรอก Code ต้องขึ้น Error)
4. แก้ไข Location ได้
5. ลบ Location ได้
```

---

## 📝 Step 1: เตรียม Prompt สร้าง Test Scenario

### วิธีใช้:
1. เปิด ChatGPT
2. Copy Prompt ด้านล่าง
3. แก้ Requirement Spec ตามระบบของคุณ
4. ส่งให้ ChatGPT

### Prompt Template:

```
สร้าง Test Scenario สำหรับ E2E Testing

## Requirement Spec:
ระบบ: Master Data - Setup Location
URL: https://qaqc.mangoanywhere.com/production.anywhere/page/master/v_mas_bd_mas500
Login: https://qaqc.mangoanywhere.com/production.anywhere/page/authentication/login/

ฟังก์ชันที่ต้องทดสอบ:
1. เปิดหน้า Setup Location ได้
2. เพิ่ม Location ใหม่ได้ (กรอก Code, Name, Remark, Status)
3. Validate required field (ไม่กรอก Location Code ต้องขึ้น Error)
4. ตรวจสอบ Location Code ซ้ำไม่ได้
5. แก้ไข Location ได้ (Name, Remark)
6. ลบ Location ได้

## ข้อกำหนด:
- สร้าง 5 Test Scenarios
- แต่ละ Scenario มี:
  - Test Case ID (TC001-TC005)
  - Test Case Name (ชื่อสั้นๆ ภาษาอังกฤษ)
  - Objective (วัตถุประสงค์)
  - Pre-condition (เงื่อนไขเบื้องต้น)
  - Test Steps (ขั้นตอนทดสอบ)
  - Expected Result (ผลลัพธ์ที่คาดหวัง)
- เขียนภาษาไทยที่เข้าใจง่าย

กรุณาสร้างในรูปแบบตาราง
```

### ผลลัพธ์ที่คาดหวัง:
ChatGPT จะสร้างตาราง Test Scenario 5 ตัว พร้อม Test Steps ละเอียด

---

## 📝 Step 2: เตรียม Prompt สร้าง Test Script

หลังได้ Test Scenario จาก Step 1 แล้ว ใช้ Prompt นี้สร้าง Test Script

### วิธีใช้:
1. Copy Test Scenario ที่ได้จาก Step 1
2. Copy Prompt ด้านล่าง
3. วางทั้ง 2 อย่างลงใน ChatGPT
4. รอ ChatGPT สร้าง Test Script

### Prompt Template:

```
สร้าง Test Script แบบ E2E Testing จาก Test Scenario

## Test Scenario ที่ได้จาก Step 1:
[วาง Test Scenario ที่ ChatGPT สร้างให้ตรงนี้]

## ข้อกำหนด Test Script:

### 1. โครงสร้างและความง่าย:
- โครงสร้างเรียบง่าย ไม่ซับซ้อน
- ใช้ syntax ง่ายที่สุด
- ทุกบรรทัดต้องมี comment อธิบาย

### 2. Framework: Robot Framework + Playwright
- ใช้ Robot Framework 7.0+
- ใช้ Browser Library (Playwright)
- Browser: Chrome
- Headless: False (เพื่อให้เห็นหน้าจอขณะ Workshop)
- ภาษาที่ใช้ JavaScript

### 3. โครงสร้างโปรเจค:

```
workshop_robot/
├── resources/
│   ├── base_setup.robot              # Browser config + Login
│   └── setup_location_keywords.robot # Page actions
├── tests/
│   └── setup_location_tests.robot    # 5 Test Cases
├── debug/
│   └── inspect_page.robot            # เปิดหน้าเว็บให้ตรวจสอบ elements
└── results/                           # Test reports (auto-generated)
```

### 4. ข้อกำหนดสำคัญ:
- **ต้องมี Login flow** ตั้งแต่ต้นใน base_setup.robot
- ใช้ข้อมูล Login จาก Requirement Spec
- สร้าง Keywords ที่จำเป็นสำหรับแต่ละ Test Scenario

### 5. Test Cases ที่ต้องสร้าง:
สร้างตาม Test Scenario 5 ตัวที่ได้จาก Step 1
- TC001: Verify Page Load
- TC002: Add New Location (Success)
- TC003: Validate Required Field
- TC004: Edit Location
- TC005: Delete Location

### 6. ข้อกำหนดเพิ่มเติม:

✅ **Comment ภาษาไทย:** ทุกบรรทัดต้องมี comment อธิบายว่า "ทำอะไร"

✅ **Wait Strategy:** ใช้ `Wait For Elements State` ก่อน interact กับ element

✅ **Error Handling:** ใช้ TRY/EXCEPT สำหรับ dialog ที่อาจปรากฏ

### 7. Output Format:

กรุณาสร้างไฟล์ทั้ง 3 ไฟล์พร้อมโค้ดครบถ้วน โดย:
1. แสดงชื่อไฟล์และ path ชัดเจน:
   - `resources/base_setup.robot`
   - `resources/setup_location_keywords.robot`
   - `tests/setup_location_tests.robot`
2. มี comment ภาษาไทยทุกบรรทัด
3. ต้องมี Login flow ครบถ้วนใน base_setup.robot
4. เรียงลำดับตาม: base_setup.robot → setup_location_keywords.robot → setup_location_tests.robot
5. พร้อมคำสั่งรัน test
```

---

## 📖 Step 3: สร้างโครงสร้างโปรเจคใน VS Code

### สร้างโครงสร้างโฟลเดอร์และไฟล์

```powershell
# สร้างโฟลเดอร์
mkdir resources, tests, debug, results
```

สร้างไฟล์ 3 ไฟล์:
- `resources/base_setup.robot`
- `resources/setup_location_keywords.robot`
- `tests/setup_location_tests.robot`

### Copy โค้ดจาก ChatGPT

นำโค้ดที่ ChatGPT สร้างให้จาก Step 2 มาวางในแต่ละไฟล์

### ติดตั้ง Dependencies

```powershell
pip install robotframework robotframework-browser
rfbrowser init
```

### รัน Test

```powershell
cd workshop_robot; robot --outputdir results tests\setup_location_tests.robot
```

### ดู Report

```powershell
start results\report.html
```

---

## 🐛 Debug: หา Selector เมื่อ Test Fail

### เมื่อไหร่ใช้?
- Test fail เพราะหา element ไม่เจอ
- Selector ผิด หรือเปลี่ยนแปลง
- ต้องการตรวจสอบ elements บนหน้าเว็บ

### Prompt สร้าง Debug Script:

Copy Prompt นี้ส่งให้ ChatGPT เพื่อสร้างไฟล์ Debug:

```
สร้างไฟล์ debug/inspect_page.robot สำหรับ Robot Framework + Browser Library

## ข้อกำหนด:
1. เปิด Browser (Chrome, Headless: False)
2. Login เข้าระบบด้วยข้อมูล:
   - Login URL: https://qaqc.mangoanywhere.com/production.anywhere/page/authentication/login/
   - Company: เลือกอันแรกบนสุดจาก Select2 dropdown
   - Username: BM
   - Password: 1
3. แสดง Log ทุกขั้นตอน (Step 1, 2, 3, 4) พร้อม Console output
4. ใช้ TRY/EXCEPT สำหรับแต่ละขั้นตอน
5. หยุด Browser ไว้ 90 วินาที เพื่อให้เวลาตรวจสอบ
6. ปิด Browser

## ข้อกำหนดโค้ด:
- ใช้ css=.select2-selection สำหรับคลิก Company dropdown
- ใช้ xpath=(//li[contains(@class,'select2-results__option')])[1] สำหรับเลือก Company แรก
- ใช้ css=input[placeholder="Username"] และ css=input[placeholder="Password"]
- ใช้ Type Text แทน Fill Text
- ใช้ xpath=(//button[contains(text(),'Login') or contains(text(),'เข้าสู่ระบบ')])[1] สำหรับปุ่ม Login
- Comment ภาษาไทยทุกบรรทัด
- แสดง URL หลัง Login
- แสดงคำสั่งรัน: robot --outputdir results debug\inspect_page.robot
```

### วิธีใช้:

**1. สร้างไฟล์ Debug**
- Copy Prompt ด้านบน → ส่งให้ ChatGPT
- Copy โค้ดที่ได้ → วางในไฟล์ `debug/inspect_page.robot`

**2. รัน Debug Script**
```powershell
robot --outputdir results debug\inspect_page.robot
```

**3. ตรวจสอบ Elements**
เมื่อ Browser เปิด:
- กด **F12** → เปิด DevTools
- กด **Ctrl+Shift+C** → Element Picker
- คลิกที่ element → ดู selector (text=, css=, id=)

**4. แก้ไข Selector**
Copy selector ที่เจอ → แก้ใน `resources/setup_location_keywords.robot`

---

## 💡 กำหนดการสอน Workshop (60 นาที)

### ⏰ 0-10 นาที: เตรียมเครื่อง
**ผู้สอนทำ:**
- อธิบาย E2E Testing คืออะไร
- แสดง Requirement Spec ตัวอย่าง

**ผู้เรียนทำ:**
- เปิด VS Code
- ติดตั้ง Extension: Robot Framework Language Server
- สร้างโฟลเดอร์ `workshop_robot`

---

### ⏰ 10-20 นาที: สร้าง Test Scenario
**ผู้สอนทำ:**
- เปิด ChatGPT
- Copy Prompt สร้าง Test Scenario (Step 1)
- วาง Requirement Spec ของระบบ
- ส่งให้ ChatGPT
- แสดงผลลัพธ์ (ตาราง Test Scenario 5 ตัว)

**ผู้เรียนทำ:**
- ดู Test Scenario ที่ ChatGPT สร้างให้
- เข้าใจแต่ละ Test Case

---

### ⏰ 20-40 นาที: สร้างโครงสร้างและ Test Script
**ผู้สอนทำ:**
- แสดงวิธีสร้างโฟลเดอร์ใน VS Code (mkdir ...)
- Copy Test Scenario จาก Step 1
- Copy Prompt สร้าง Test Script (Step 2)
- ส่งให้ ChatGPT
- แสดงโค้ด 3 ไฟล์ที่ ChatGPT สร้างให้

**ผู้เรียนทำ:**
- สร้างโครงสร้างโฟลเดอร์ (mkdir resources, tests, debug, results)
- สร้างไฟล์ 3 ไฟล์:
  - resources/base_setup.robot
  - resources/setup_location_keywords.robot
  - tests/setup_location_tests.robot
- (Optional) สร้าง debug/inspect_page.robot สำหรับตรวจสอบ elements
- Copy-Paste โค้ดจาก ChatGPT
- บันทึกไฟล์
- ติดตั้ง Dependencies (pip install...)

---

### ⏰ 40-50 นาที: รัน Test
**ผู้สอนทำ:**
- แสดงวิธีรัน Test (`robot --outputdir results test_cases.robot`)
- รัน Test แบบเห็นหน้าจอ (Headless=False)
- แสดง Report (report.html, log.html)

**ผู้เรียนทำ:**
- รัน Test ตามตัวเอง
- ดู Browser เปิดทดสอบอัตโนมัติ
- เปิด Report ดูผลลัพธ์

---

### ⏰ 50-60 นาที: ถาม-ตอบ + Debug
**ผู้สอนทำ:**
- ตอบคำถาม
- แก้ปัญหาที่เจอ
- แสดงวิธีใช้ debug/inspect_page.robot หา element
- แสดงวิธีแก้ไข Test Case

**ผู้เรียนทำ:**
- ถามคำถาม
- ลองใช้ debug script หา selector
- ทดลองแก้ไข Test Script
- รัน Test ใหม่

---

## 📚 เอกสารประกอบ Workshop

ให้ผู้เรียนหลัง Workshop:
1. **BEGINNER_GUIDE.md** - คู่มือมือใหม่ฉบับเต็ม (2 ชม)
2. **WORKSHOP_GUIDE.md** - Concept แบบละเอียด
3. **requirements_workshop.txt** - Dependencies สำหรับติดตั้ง

---

## 🔧 Troubleshooting

### ปัญหาที่อาจเจอขณะ Workshop

#### 1. ChatGPT สร้าง Test Scenario ไม่ตรงต้องการ
**แก้:** เพิ่มรายละเอียดใน Requirement Spec ให้ชัดเจนขึ้น

#### 2. ChatGPT สร้างโค้ดโครงสร้างซับซ้อน (มากกว่า 3 ไฟล์)
**แก้:** เน้นย้ำ "3 ไฟล์เท่านั้น ห้ามสร้างเพิ่ม" ใน Prompt

#### 3. Comment ไม่ใช่ภาษาไทย
**แก้:** เพิ่ม "ทุก comment ต้องเป็นภาษาไทยเท่านั้น" ใน Prompt

#### 4. Login flow ไม่ทำงาน
**แก้:** ตรวจสอบ:
- Company dropdown เป็น Select2 ต้อง Click 2 ครั้ง
- URL Login ถูกต้อง
- Username/Password ถูกต้อง

#### 5. Test fail เพราะหา Element ไม่เจอ
**แก้:** ใช้ debug/inspect_page.robot:
1. รัน `robot --outputdir results debug\inspect_page.robot`
2. กด F12 เปิด DevTools
3. ใช้ Element Picker (Ctrl+Shift+C) หา selector ใหม่
4. แก้ใน resources/setup_location_keywords.robot

#### 6. Test fail เพราะ Timeout
**แก้:** เพิ่ม Timeout เป็น 60s: `timeout=60s`

#### 7. Browser ไม่เปิด
**แก้:** รัน `rfbrowser init` ใหม่

---

## ✨ ข้อดีของวิธีนี้

✅ **สอนง่าย:** แบ่งเป็น 2 Step ชัดเจน (Scenario → Script)  
✅ **เข้าใจง่าย:** มี Test Scenario ก่อน ทำให้เห็นภาพ  
✅ **ประหยัดเวลา:** ไม่ต้องเขียนโค้ดเอง ใช้ ChatGPT  
✅ **E2E Testing จริง:** มี Login flow ตั้งแต่ต้น  
✅ **เหมาะกับ Workshop:** 1 ชม พอดี ไม่เร็วไม่ช้า  
✅ **มือใหม่ทำได้:** Copy-Paste แล้วรันได้เลย  

---

## 📝 Checklist สำหรับผู้สอน

### ก่อน Workshop:
- [ ] ทดสอบ Prompt ทั้ง 2 Step กับ ChatGPT
- [ ] ทดสอบโค้ดที่ ChatGPT สร้างให้ว่ารันได้
- [ ] เตรียม requirements_workshop.txt
- [ ] เตรียม Requirement Spec ของระบบที่จะสอน
- [ ] ตรวจสอบ Login ยังใช้ได้อยู่

### ขณะ Workshop:
- [ ] อธิบาย E2E Testing คืออะไร (5 นาที)
- [ ] แสดง Step 1: สร้าง Test Scenario (10 นาที)
- [ ] แสดง Step 2: สร้าง Test Script (20 นาที)
- [ ] ให้ผู้เรียนรัน Test (10 นาที)
- [ ] ถาม-ตอบ (15 นาที)

### หลัง Workshop:
- [ ] ส่งโค้ดทั้งหมดให้ผู้เรียน
- [ ] ส่งเอกสารประกอบ (BEGINNER_GUIDE.md, WORKSHOP_GUIDE.md)
- [ ] ส่ง Prompt ทั้ง 2 Step

---

**สร้างโดย:** QA Team  
**สำหรับ:** Workshop 1 ชั่วโมง - E2E Testing สำหรับ Beginner  
**Method:** สร้าง Test Scenario ก่อน → สร้าง Test Script → รัน Test → ดู Report  
**อัพเดทล่าสุด:** November 26, 2025