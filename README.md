# thai-fda-supplement-checker
A mobile application for Thai FDA registration verification of dietary supplements using YOLO object detection and OCR.
# Thai FDA Supplement Checker

ระบบตรวจสอบผลิตภัณฑ์เสริมอาหารด้วยเทคโนโลยี AI และ Computer Vision

## 1. ภาพรวมโปรเจกต์ (Project Overview)

Thai FDA Supplement Checker เป็นแอปพลิเคชันบนระบบปฏิบัติการ Android ที่พัฒนาขึ้นเพื่อช่วยตรวจสอบข้อมูลผลิตภัณฑ์เสริมอาหาร โดยประยุกต์ใช้เทคโนโลยี Artificial Intelligence (AI) และ Computer Vision ในการประมวลผลภาพและตรวจสอบเลขสารบบอาหาร (เลข อย.)

ผู้ใช้สามารถถ่ายภาพผลิตภัณฑ์ผ่านกล้องโทรศัพท์มือถือหรือเลือกรูปภาพจากอุปกรณ์ จากนั้นระบบจะส่งภาพไปประมวลผลผ่าน Backend โดยใช้ YOLO สำหรับตรวจจับผลิตภัณฑ์ และใช้ OpenAI API ช่วยอ่านข้อความเพื่อค้นหาเลข อย. ก่อนนำข้อมูลไปตรวจสอบกับแหล่งข้อมูลที่ระบบเชื่อมต่ออยู่

โปรเจกต์นี้ครอบคลุมการพัฒนาทั้ง Mobile Application และ Backend รวมถึงการออกแบบ API และระบบจัดการข้อมูลผู้ใช้งาน

## 2. ความสามารถของระบบ (Key Features)

- **Product Detection:** ตรวจจับผลิตภัณฑ์จากภาพด้วย YOLO Object Detection
- **AI-Powered Text Extraction:** ใช้ OpenAI API ช่วยอ่านข้อความและค้นหาเลขสารบบอาหารจากข้อมูลผลิตภัณฑ์
- **FDA Information Verification:** ตรวจสอบข้อมูลผลิตภัณฑ์จากแหล่งข้อมูลที่ระบบเชื่อมต่อ
- **Image Capture and Selection:** รองรับการถ่ายภาพผ่านกล้องและเลือกรูปภาพจากอุปกรณ์
- **User Authentication:** รองรับการสมัครสมาชิกและเข้าสู่ระบบด้วย JWT
- **Checking History:** รองรับการจัดเก็บและเรียกดูประวัติการตรวจสอบ
- **REST API:** เชื่อมต่อและรับส่งข้อมูลระหว่าง Android Application และ Backend

## 3. System Architecture

ระบบแบ่งการทำงานออกเป็น 3 ส่วนหลัก ได้แก่ Mobile Application, Backend และส่วนประมวลผล AI

```text
              Android Application
                    (Kotlin)
                       |
                       | REST API
                       |
                       v
                Python Backend
                   (FastAPI)
                       |
              +--------+--------+
              |                 |
              v                 v
        YOLO Detection      OpenAI API
              |                 |
              +--------+--------+
                       |
                       v
             FDA Information
                Verification
                       |
                       v
               SQLite Database
```

## 4. เทคโนโลยีที่ใช้ (Technology Stack)

| ส่วนประกอบ | เทคโนโลยี |
|---|---|
| Mobile Application | Kotlin, Android |
| User Interface | XML Layout |
| Backend | Python, FastAPI |
| Object Detection | YOLO |
| AI Integration | OpenAI API |
| Database | SQLite |
| Authentication | JWT |
| API Communication | REST API, Retrofit |
| Version Control | Git, GitHub |

## 5. โครงสร้างโปรเจกต์ (Project Structure)

```text
thai-fda-supplement-checker/
│
├── backend/
│   ├── app.py
│   ├── auth.py
│   ├── detect.py
│   ├── preprocess_fda.py
│   ├── requirements.txt
│   └── .env.example
│
├── frontend/
│   ├── app/
│   │   └── src/
│   ├── gradle/
│   ├── build.gradle.kts
│   └── settings.gradle.kts
│
├── .gitignore
└── README.md
```

## 6. การติดตั้งและเริ่มต้นใช้งาน (Installation)

### 6.1 Clone Repository

```bash
git clone https://github.com/prapaporn-tac/thai-fda-supplement-checker.git
```

### 6.2 ติดตั้ง Backend Dependencies

เข้าไปยังโฟลเดอร์ Backend

```bash
cd thai-fda-supplement-checker/backend
```

ติดตั้ง Dependencies ที่จำเป็น

```bash
pip install -r requirements.txt
```

### 6.3 ตั้งค่า Environment Variables

สร้างไฟล์ `.env` ภายในโฟลเดอร์ `backend` โดยอ้างอิงจากไฟล์ `.env.example`

กำหนดค่าตัวแปรที่จำเป็น เช่น

```env
OPENAI_API_KEY=your_openai_api_key
FDA_SECRET_KEY=your_random_secret_key
```

หมายเหตุ: ควรจัดเก็บ API Key และ Secret Key ไว้ใน Environment Variables และไม่เผยแพร่ข้อมูลดังกล่าวลงใน Repository

### 6.4 เริ่มต้น Backend Server

```bash
uvicorn app:app --reload
```

### 6.5 ติดตั้ง Android Application

1. เปิดโปรเจกต์ด้วย Android Studio โดยเลือกโฟลเดอร์ `frontend`
2. รอให้ Gradle Sync ดำเนินการจนเสร็จสมบูรณ์
3. ตรวจสอบการตั้งค่า Backend URL ให้ตรงกับสภาพแวดล้อมที่ใช้งาน
4. Run Application ผ่าน Android Emulator หรืออุปกรณ์ Android

## 7. Security

ระบบมีการนำแนวทางด้านความปลอดภัยมาใช้ ได้แก่

- จัดเก็บ API Key และ Secret Key ผ่าน Environment Variables
- ใช้ JSON Web Token (JWT) สำหรับจัดการ Authentication
- ใช้ PBKDF2-HMAC-SHA256 สำหรับ Password Hashing
- แยกไฟล์ตั้งค่าที่มีข้อมูลสำคัญออกจาก Source Code Repository

## 8. Application Screenshots

สามารถเพิ่มภาพหน้าจอการทำงานของแอปพลิเคชันในส่วนนี้ เพื่อแสดงตัวอย่างการใช้งานและผลลัพธ์จากระบบ

## 9. Project Status

โปรเจกต์นี้พัฒนาขึ้นเพื่อประยุกต์ใช้ความรู้ด้าน Software Development, Artificial Intelligence และ Computer Vision ในการสร้างแอปพลิเคชันสำหรับตรวจสอบข้อมูลผลิตภัณฑ์เสริมอาหาร

## 10. Disclaimer

โปรเจกต์นี้จัดทำขึ้นเพื่อการศึกษาและเป็นเครื่องมือช่วยตรวจสอบข้อมูลเบื้องต้นเท่านั้น ผลการตรวจสอบไม่ถือเป็นการรับรองอย่างเป็นทางการจากสำนักงานคณะกรรมการอาหารและยา (อย.) ผู้ใช้งานควรตรวจสอบข้อมูลกับแหล่งข้อมูลทางการเพิ่มเติม
