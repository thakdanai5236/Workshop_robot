# 📚 Workshop Documentation

> 🎯 **คู่มือและเอกสารประกอบการสอน Robot Framework + Playwright**  
> ครบทุกระดับ: มือใหม่ → Workshop → AI Prompt Template

[![Robot Framework](https://img.shields.io/badge/Robot%20Framework-7.0%2B-blue)](https://robotframework.org/)
[![Playwright](https://img.shields.io/badge/Playwright-1.40%2B-green)](https://playwright.dev/)
[![Python](https://img.shields.io/badge/Python-3.11%2B-yellow)](https://www.python.org/)

---

## 📋 สารบัญ

- [ภาพรวม](#ภาพรวม)
- [เอกสารที่มีอยู่](#เอกสารที่มีอยู่)
- [เลือกเอกสารที่เหมาะกับคุณ](#เลือกเอกสารที่เหมาะกับคุณ)
- [เริ่มต้นใช้งาน](#เริ่มต้นใช้งาน)
- [วิธีใช้เอกสาร](#วิธีใช้เอกสาร)
- [FAQ](#faq)

---

## 🎯 ภาพรวม

โฟลเดอร์ `docs/` นี้รวบรวมเอกสารสำหรับการเรียนรู้และสอน Robot Framework + Playwright Testing  
มีเอกสาร **7 ไฟล์** ครบทุกระดับ จากมือใหม่ไปจนถึง AI Prompt

---

## 📚 เอกสารที่มีอยู่ (3 ไฟล์)

### 1. **PROMPT_BEGINNER.md** ⭐ หลัก
**สำหรับ:** สร้าง Test Scenario + Test Script ด้วย ChatGPT  
**ระยะเวลา:** Workshop 1 ชั่วโมง  
**รูปแบบ:** 2 Steps (Scenario → Script)  
**เนื้อหา:**
- **Step 1:** ใช้ ChatGPT สร้าง Test Scenario จาก Requirement Spec
- **Step 2:** ใช้ ChatGPT สร้าง Test Script (Robot Framework)
- **Step 3:** รัน Test และดู Report
- มี Login flow ตั้งแต่ต้น (E2E Testing)
- โครงสร้างง่าย (3 ไฟล์เท่านั้น)
- Comment ภาษาไทยทุกบรรทัด

**เหมาะกับ:**
- จัด Workshop สอนคน 1 ชม
- ต้องการโค้ดที่มือใหม่เข้าใจง่าย
- ต้องการสร้าง Test Scenario ก่อนเขียน Script

---

### 2. **README.md** (ไฟล์นี้)
**สำหรับ:** Overview เอกสารใน docs/  
**เนื้อหา:**
- รายชื่อเอกสารทั้งหมด
- วิธีใช้แต่ละไฟล์
- วิธีติดตั้ง Dependencies

**เหมาะกับ:**
- มาเจอโฟลเดอร์ docs/ ครั้งแรก
- ต้องการภาพรวม

---

### 3. **requirements.txt** 📦
**สำหรับ:** Dependencies สำหรับ Workshop  
**เนื้อหา:**
- 4 packages หลัก (minimal setup)
- คำสั่ง install สำหรับ Windows/macOS/Linux
- Troubleshooting

**เหมาะกับ:**
- ต้องการติดตั้งแค่สิ่งที่จำเป็น
- ใช้ควบคู่กับ PROMPT_BEGINNER.md

---

## 🎯 วิธีใช้เอกสารนี้

### สำหรับ Workshop 1 ชั่วโมง ⭐

#### ก่อน Workshop (เตรียมการ):
1. ส่ง `requirements.txt` ให้ผู้เรียนติดตั้งก่อน
2. เปิด `PROMPT_BEGINNER.md` ทดลอง 2 Steps:
   - Step 1: สร้าง Test Scenario ด้วย ChatGPT
   - Step 2: สร้าง Test Script ด้วย ChatGPT
3. ทดสอบโค้ดที่ได้ว่ารันได้

#### ขณะ Workshop (สอน):
1. **0-10 นาที:** อธิบาย E2E Testing + เตรียมเครื่อง (VS Code)
2. **10-20 นาที:** ทำ Step 1 - สร้าง Test Scenario จาก Requirement
3. **20-40 นาที:** ทำ Step 2 - สร้าง Test Script (3 ไฟล์)
4. **40-50 นาที:** รัน Test + ดู Report
5. **50-60 นาที:** ถาม-ตอบ

#### หลัง Workshop:
1. ส่งโค้ดทั้งหมดให้ผู้เรียน
2. ส่ง `PROMPT_BEGINNER.md` เพื่อให้ลองสร้างระบบอื่นเอง

---

## 🚀 เริ่มต้นใช้งาน

### ขั้นที่ 1: ติดตั้ง Dependencies

```powershell
# ติดตั้ง Python packages
pip install -r requirements.txt

# ติดตั้ง Playwright browsers
rfbrowser init
```

### ขั้นที่ 2: เลือกเอกสาร

ดู[เลือกเอกสารที่เหมาะกับคุณ](#เลือกเอกสารที่เหมาะกับคุณ) ด้านบน

### ขั้นที่ 3: เริ่มเรียนรู้

เปิดไฟล์ที่เลือก และทำตามคำแนะนำ

---

## 📖 วิธีใช้ PROMPT_BEGINNER.md

### Step 1: สร้าง Test Scenario
```
1. เปิด PROMPT_BEGINNER.md → หา "Step 1: เตรียม Prompt สร้าง Test Scenario"
2. Copy Prompt Template
3. แก้ Requirement Spec ตามระบบที่ต้องการทดสอบ
4. วาง Prompt ลงใน ChatGPT
5. ได้ Test Scenario 5 ตัว ในรูปแบบตาราง
```

### Step 2: สร้าง Test Script
```
1. เปิด PROMPT_BEGINNER.md → หา "Step 2: เตรียม Prompt สร้าง Test Script"
2. Copy Test Scenario จาก Step 1
3. Copy Prompt Template
4. วางทั้ง 2 อย่างลงใน ChatGPT
5. ได้โค้ด 3 ไฟล์:
   - resources/base_setup.robot (Browser + Login)
   - resources/setup_location_keywords.robot (Actions)
   - tests/setup_location_tests.robot (5 Test Cases)
```

### Step 3: รัน Test
```
1. สร้างโฟลเดอร์ workshop_robot ใน VS Code
2. สร้างโครงสร้าง: mkdir resources, tests, results
3. สร้างไฟล์ 3 ไฟล์ → Copy-Paste โค้ด
4. ติดตั้ง: pip install -r requirements.txt
5. รัน: robot --outputdir results tests\setup_location_tests.robot
6. ดู Report: start results\report.html
```

---

## ❓ FAQ

### Q1: ต้องมีความรู้โค้ดก่อนไหม?

**A:** ไม่ต้อง! Workshop นี้เหมาะกับมือใหม่ที่ไม่เคยเขียนโค้ด ChatGPT จะสร้างโค้ดให้หมด

---

### Q2: ChatGPT สร้าง Test Scenario ไม่ตรงต้องการ แก้ยังไง?

**A:** เพิ่มรายละเอียดใน Requirement Spec ให้มากขึ้น เช่น:
- ระบุฟังก์ชันที่ต้องทดสอบชัดเจน
- บอกว่าต้องการ Test Cases กี่ตัว
- บอก Pre-condition และ Expected Result

---

### Q3: อยากใช้กับระบบอื่น แก้ตรงไหน?

**A:** แก้ 3 ส่วนใน Prompt:
1. **Requirement Spec** - เปลี่ยนเป็นระบบของคุณ
2. **URL + Login** - เปลี่ยน URL และข้อมูล Login
3. **Selectors** - ใช้ Browser DevTools หา selector ใหม่

---

### Q4: ติด Error ขณะติดตั้ง แก้ยังไง?

**A:** ดู Troubleshooting ใน `requirements_workshop.txt`

---

### Q5: ใช้เวลานานกว่า 1 ชม จะทำยังไง?

**A:** ลดขั้นตอน:
- เตรียมโค้ดสำเร็จไว้ล่วงหน้า (ไม่ต้องให้ผู้เรียนทำ Step 2)
- ให้ผู้เรียนแค่รัน Test และแก้ไขโค้ด
- ใช้เวลา 30-40 นาที

---

## 🛠️ Tech Stack

| Technology | Version | Purpose |
|------------|---------|---------|
| **Python** | 3.11+ | Runtime |
| **Robot Framework** | 7.0+ | Test framework |
| **Browser Library** | 18.0+ | Playwright wrapper for Robot Framework |

---

## 📞 Support & Resources

- **เอกสารเพิ่มเติม:** อยู่ใน folder เดียวกัน (docs/)
- **Official Docs:**
  - [Robot Framework](https://robotframework.org/)
  - [Browser Library](https://robotframework-browser.org/)
  - [Playwright](https://playwright.dev/)

---

## ✨ Version History

### v1.0.0 (2025-11-26)
- ✅ สร้างเอกสาร 7 ไฟล์ครบถ้วน
- ✅ Support 3 ระดับ: Beginner / Intermediate / Advanced
- ✅ พร้อมใช้สอนหรือ self-study
- ✅ รองรับการสร้างโปรเจคใหม่ด้วย AI

---

**ที่ตั้งเอกสาร:** `test_e2e/docs/`  
**อัพเดทล่าสุด:** November 26, 2025  
**เวอร์ชัน:** 1.0.0
