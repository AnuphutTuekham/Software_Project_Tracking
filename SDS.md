
# เอกสารข้อกำหนดความต้องการทางซอฟต์แวร์ (Software Requirement Specification: SRS)

**โครงการ:**  ระบบติดตามโครงงานซอฟต์แวร์ (Software Project Tracking System)  
**เวอร์ชัน:** 1.0  
**วันที่:** 16 กรกฎาคม 2026  

---

## 1. บทนำ (Introduction)

### วัตถุประสงค์ (Purpose)
เพื่อระบุข้อกำหนดและเป้าหมายในการพัฒนาระบบ GitScrum ซึ่งเป็นระบบเว็บแอปพลิเคชันตัวกลางในการรวบรวมข้อมูลกิจกรรมเชิงลึกจากระบบภายนอก มาประมวลผลด้วยปัญญาประดิษฐ์ (AI Engine) เพื่ออำนวยความสะดวกในการติดตามความคืบหน้า ประเมินความเสี่ยง และสรุปรายงานโครงงานสำหรับนักศึกษาและอาจารย์ที่ปรึกษาอย่างมีประสิทธิภาพ

### ขอบเขต (Scope)

#### สิ่งที่ซอฟต์แวร์ทำได้
- เปิดรับข้อมูลกิจกรรมจากระบบควบคุมเวอร์ชัน (Git Provider) และบอร์ดจัดการโครงการ (Project Board) ผ่านระบบ Webhooks แบบเรียลไทม์
- ใช้ AI สรุปความคืบหน้ารายวัน (Daily Scrum) และประเมินความเสี่ยงต่อหมุดหมายรายสัปดาห์ (Weekly & Milestone Analyst) เป็นภาษาไทย
- แสดงภาพรวมความล่าช้าของโครงงานทั้งหมดผ่านแดชบอร์ดสัญญาณไฟสี (Project Health Matrix) และกราฟสัดส่วนการมีส่วนร่วม (Contribution Chart)

#### สิ่งที่ซอฟต์แวร์ทำไม่ได้
- ระบบนี้ไม่ใช่เครื่องมือสำหรับเขียนโค้ด (Code Editor) หรือเครื่องมือจัดการบอร์ดงานโดยตรง แต่ทำหน้าที่ดึงข้อมูลกิจกรรมมาจากระบบภายนอกเท่านั้น
- ระบบไม่สามารถแก้ไข สั่งลบ หรือเข้าถึงประวัติไฟล์ซอร์สโค้ดและข้อมูลการ์ดงานบน Git Repository ส่วนตัวของผู้ใช้งานได้โดยตรง นอกเหนือจากส่วนที่ได้รับสิทธิ์ผ่าน Webhook

### คำจำกัดความและตัวย่อ (Definitions & Acronyms)

- **Git Provider:** บริการระบบควบคุมเวอร์ชันสำหรับซอฟต์แวร์ เช่น GitHub หรือ GitLab
- **Webhook:** กลไกการส่งข้อมูลแจ้งเตือนเหตุการณ์แบบเรียลไทม์อัตโนมัติจากระบบหนึ่งไปยังอีกระบบหนึ่ง
- **Daily Scrum:** กระบวนการสรุปกิจกรรมการทำงานในรอบ 24 ชั่วโมง (ทำอะไรเสร็จ จะทำอะไรต่อ และปัญหาที่พบ)
- **Project Health Matrix:** ตารางแดชบอร์ดแสดงสถานะความราบรื่นของโครงการโดยใช้ระดับสี (เขียว = ปกติ, เหลือง = เริ่มช้า, แดง = ล่าช้า)
- **LLM API:** ช่องทางเชื่อมต่อโปรแกรมประยุกต์กับปัญญาประดิษฐ์แบบจำลองภาษาขนาดใหญ่ (Large Language Model) เช่น Gemini API

### การอ้างอิง (References)

1. IEEE Std 830-1998, *IEEE Recommended Practice for Software Requirements Specifications.*
2. Agile Alliance, *Subcommittee for Agile Project Management and Metrics Tracking with Version Control Data (2024).*

---

## 2. คำอธิบายโดยรวม (Overall Description)

### มุมมองผลิตภัณฑ์ (Product Perspective)

GitScrum ทำหน้าที่เป็นระบบเว็บแอปพลิเคชันอิสระ (Standalone Web Application) ที่ทำงานร่วมกับระบบภายนอกผ่าน API โดยตัวระบบจะติดตั้งบนโครงสร้าง Serverless (Cloudflare Workers) เพื่อรองรับการรับข้อมูล (Data Ingestion Pipeline) และเชื่อมโยงฐานข้อมูล Cloudflare D1 กับส่วนแสดงผลที่พัฒนาด้วย Next.js

```text
[ GitHub / GitLab ]
        │
        │ Webhooks Payload
        ▼
+-----------------------+       +-----------+
|   GitScrum Backend    |<----->|  LLM API  |
+-----------------------+       +-----------+
              │
              │
              ▼
+-----------------------+
|    Cloudflare D1      |
+-----------------------+
       ▲           ▲
       │           │
       │           │
+----------------+  +----------------+
| Student        |  | Advisor        |
| Dashboard      |  | Dashboard      |
+----------------+  +----------------+
```

### ฟังก์ชันการทำงาน (Product Functions)

- **ระบบนำเข้าและคัดกรองข้อมูลดิบ (Data Parsing):** แกะข้อมูล Commit Messages และสถานะบอร์ดงานจาก Webhook ลงฐานข้อมูล
- **ระบบตั้งเวลาและส่งประมวลผล AI (Scheduled Engine):** รัน Cron Job เพื่อส่งข้อมูลให้ AI สรุปผล
- **ระบบวิเคราะห์ระดับความเสี่ยง (Risk Assessment):** คำนวณความเร็วของงานเทียบกับกำหนดส่ง Milestone
- **ระบบแดชบอร์ดแยกสิทธิ์ (Role-Based Dashboard):** แสดงข้อมูลตามบทบาทของผู้ใช้

### ลักษณะของผู้ใช้ (User Characteristics)

#### นักศึกษา (Student)
- มีทักษะด้านไอทีเบื้องต้น
- คุ้นเคยกับ Git และ Project Board
- ต้องการระบบสรุปรายงานสำหรับการรายงานความคืบหน้า

#### อาจารย์ที่ปรึกษา (Advisor)
- มีเวลาจำกัด
- ต้องการ Executive Summary พร้อมข้อมูลเชิงสถิติและการประเมินความเสี่ยง

#### ผู้ดูแลระบบ (Admin)
- มีความรู้ด้านเทคนิค
- จัดการผู้ใช้และตรวจสอบ Webhook/API Logs

### ข้อจำกัด (General Constraints)

- การประมวลผล AI ขึ้นอยู่กับความพร้อมใช้งานของ LLM API (Gemini/OpenAI API)
- ความแม่นยำของรายงานขึ้นอยู่กับคุณภาพของ Commit Message และการอัปเดต Project Board หากข้อมูลไม่สื่อความหมาย เช่น "update" หรือ "fix" AI อาจสรุปผลได้ไม่ถูกต้อง

---

## 3. ข้อกำหนดเฉพาะ (Specific Requirements)

### ข้อกำหนดด้านฟังก์ชัน (Functional Requirements)

- **FR-1:** ระบบต้องรองรับการล็อกอินและกำหนดสิทธิ์ของ Student, Advisor และ Admin
- **FR-2:** ระบบต้องจัดเก็บ Access Token สำหรับ Git Repository อย่างปลอดภัย
- **FR-3:** ระบบต้องสรุปกิจกรรมรอบ 24 ชั่วโมงแยกตามรายบุคคล
- **FR-4:** ระบบต้องประเมินสถานะ Milestone และสร้าง Weekly Digest ทุกเย็นวันศุกร์โดยอัตโนมัติ
- **FR-5:** ระบบต้องรองรับการ Copy รายงาน AI ไปยัง Clipboard

### ข้อกำหนดด้านอินเทอร์เฟซ (External Interface Requirements)

#### User Interface
- รองรับ Responsive Design ทั้ง Desktop และ Mobile
- Dashboard ของอาจารย์ต้องแสดงผลผ่านกราฟและ Chart

#### Software Interface
- เชื่อมต่อ GitHub Webhooks API
- เชื่อมต่อ GitLab Webhooks API
- เชื่อมต่อ LLM API ผ่าน HTTPS

#### Database Interface
- Backend (Hono) ต้องติดต่อ Cloudflare D1 ผ่านระบบ Query ที่ออกแบบไว้

### ข้อกำหนดที่ไม่ใช่ฟังก์ชัน (Non-functional Requirements)

#### Security
- รหัสผ่านและ API Token ต้องเข้ารหัส (Encryption at Rest)
- การสื่อสารทั้งหมดต้องใช้ HTTPS

#### Performance
- Dashboard โหลดไม่เกิน 2 วินาที
- Webhook Endpoint รองรับอย่างน้อย 100 Requests/Second

#### Reliability
- ระบบต้องมี Uptime ไม่น้อยกว่า 99.5%

---

## 4. ภาคผนวก (Appendices)

### การจัดวาง Use Case Diagram

- **Actors ฝั่งมนุษย์**
  - Student
  - Advisor

- **Actor ฝั่งระบบ**
  - System Integration & AI Engine

System Integration & AI Engine ทำหน้าที่เรียก Use Case เบื้องหลัง ได้แก่

- Fetch Git Commits
- Process AI Summary

Use Case เหล่านี้เชื่อมโยงกลับมายัง Dashboard ของ Student และ Advisor ด้วยเส้น Association เพื่อให้แผนภาพอ่านง่ายและหลีกเลี่ยงเส้นตัดกัน
````
