# WAYOBOT: Codeless Chatbot Development

## เอกลักษณ์ของ WAYOBOT

**Friendly Rule-based Chatbot**

ไม่จำเป็นต้องฉลาดเหมือน AI แต่ต้องรู้จักถาม รู้จักตอบ รู้จักตรวจสอบข้อมูล รู้จักแก้ไขเมื่อผู้ใช้ทำผิด และไม่ทำให้ผู้ใช้รู้สึกว่ากำลังคุยกับระบบที่แข็งทื่อ

**Build Smart Chatbots Without Coding.**

ออกแบบและพัฒนาระบบสนทนาอัตโนมัติด้วย WAYOBOT ตั้งแต่การสร้าง Conversation Flow การจัดการข้อมูลผู้ใช้งาน การออกแบบระบบด้วยแนวคิด Software Engineering ไปจนถึงการเชื่อมต่อ LINE และ Deploy ระบบด้วย Docker โดยไม่จำเป็นต้องเขียนโปรแกรม

---

## Module 1: (Introduction to WAYOBOT)[https://github.com/wayobot/GetStarted/wiki/Introduction-to-WAYOBOT]

**ทำความรู้จัก Chatbot และเริ่มสร้างระบบสนทนาตัวแรก**

1. Chatbot คืออะไร และทำงานอย่างไร
2. Rule-based Chatbot vs AI Chatbot
3. ข้อดีและข้อจำกัดของ Rule-based Chatbot สำหรับธุรกิจ
4. รู้จัก WAYOBOT และองค์ประกอบต่าง ๆ
5. หลักการออกแบบ Conversation Flow
6. แนวคิดการสร้างระบบสนทนาโดยไม่ต้องเขียนโค้ด
7. ทดลองสร้าง Chatbot ตัวแรกด้วย WAYOBOT

## Module 2: Conversation Flow Design

**ออกแบบบทสนทนาให้เป็นระบบและเป็นธรรมชาติ**

1. การสร้าง Conversation Entity
2. การกำหนด Keyword และ Default Route
3. การส่งต่อบทสนทนาด้วย Forwarding
4. การออกแบบเมนูและทางเลือก (Choices)
5. การสร้าง Conditional Conversation
6. การจัดการกรณีที่ User พิมพ์ข้อความไม่ตรงกับ Keyword
7. การออกแบบ Unknown Input Handling และ Fallback Conversation
8. การออกแบบบทสนทนาให้เป็นมิตรและเป็นธรรมชาติ
9. การจัดการข้อผิดพลาดและการนำบทสนทนากลับเข้าสู่เส้นทางที่ถูกต้อง (Conversation Recovery)

## Module 3: Variables & Session Management

**จัดการข้อมูลและสถานะของผู้ใช้งานระหว่างสนทนา**

1. รู้จัก Session และ Session Variables
2. การสร้างตัวแปรเพื่อเก็บข้อมูลผู้ใช้งาน
3. การกำหนดค่าและแก้ไขตัวแปร
4. การนำตัวแปรมาใช้ในข้อความตอบกลับ
5. การตรวจสอบค่าตัวแปรด้วย Condition
6. การสร้าง User Profile ด้วย Session Variables
7. การออกแบบระบบเก็บข้อมูลชั่วคราวระหว่างสนทนา
8. การจัดการสถานะของผู้ใช้งาน (State Management)
9. การออกแบบ Session Recovery เมื่อบทสนทนาถูกขัดจังหวะ

## Module 4: Friendly Input Validation

**ออกแบบระบบตรวจสอบข้อมูลที่เป็นมิตรกับผู้ใช้งาน**

1. Input Validation คืออะไร และมีความสำคัญอย่างไร
2. การตรวจสอบข้อมูลที่ User กรอก
3. การตรวจสอบรูปแบบวันที่ ตัวเลข และข้อความ
4. การตรวจสอบข้อมูลที่จำเป็น (Required Input)
5. การออกแบบ Retry Logic เมื่อกรอกข้อมูลผิด
6. การสุ่มข้อความแจ้งเตือน (Random Error Messages)
7. การออกแบบ Friendly Input Validation
8. การป้องกัน User ติดอยู่ใน Conversation Loop
9. การกำหนดจำนวนครั้งในการกรอกข้อมูลใหม่
10. การออกแบบ Timeout Handling และแนวทางจัดการเมื่อผู้ใช้งานไม่ตอบกลับ

**ตัวอย่างการประยุกต์ใช้**

เมื่อ User กรอกวันที่ผิด แทนที่จะแสดงข้อความ Invalid Date เพียงอย่างเดียว สามารถออกแบบให้ Bot สุ่มข้อความตอบกลับได้ เช่น

- อุ๊ย! วันที่นี้ดูแปลก ๆ นะ ลองใหม่อีกครั้งครับ
- ขอวันที่อีกครั้งได้ไหมครับ
- เหมือนปฏิทินจะไม่เห็นด้วยกับวันที่นี้นะ 555

ผู้เรียนจะได้เรียนรู้การนำแนวคิด Game Design และ Randomization มาประยุกต์ใช้เพื่อสร้างประสบการณ์การสนทนาที่สนุกและเป็นมิตร โดยยังคงรักษาความถูกต้องของระบบ

## Module 5: Object-Oriented Chatbot Design

**ออกแบบระบบสนทนาด้วยแนวคิด Software Engineering**

1. แนวคิด Object-Oriented Programming
2. การแบ่ง Conversation ออกเป็น Context
3. การออกแบบ Context ให้สามารถนำกลับมาใช้ใหม่
4. Inheritance และการสืบทอด Conversation
5. การออกแบบ Base Context
6. การ Override และปรับแต่ง Conversation
7. การเรียกใช้ Context อื่น (Context Reusability)
8. ความแตกต่างระหว่าง Inheritance และ Context Reuse
9. การออกแบบระบบ Chatbot ให้ขยายต่อได้ง่าย

**ตัวอย่างโครงสร้าง**

Base Context: `faq.context` — คำถามที่พบบ่อยและคำตอบพื้นฐาน

- `welcome.context` — สืบทอดจาก FAQ และเพิ่มบทสนทนาต้อนรับ
- `support.context` — สืบทอดจาก FAQ และเพิ่มระบบช่วยเหลือ

Context Reusability:

- `catalog.context` — เรียกใช้ซ้ำจาก Context อื่นเพื่อแสดงรายการสินค้า

## Module 6: Building a Product Catalog

**สร้างระบบร้านค้าและระบบสั่งซื้อสินค้าด้วย Chatbot**

1. การออกแบบเมนูสินค้า
2. การสร้าง Product Catalog
3. การแสดงรายการสินค้าแบบ Dynamic
4. การใช้ตัวแปรเก็บรหัสสินค้า
5. การเลือกสินค้าและแสดงรายละเอียด
6. การสร้าง Shopping Cart ด้วย Session Variables
7. การออกแบบระบบสั่งซื้อสินค้าเบื้องต้น
8. การแยก Catalog Context ออกจาก Business Logic
9. การนำ Context Reusability มาประยุกต์ใช้กับระบบร้านค้า

## Module 7: Text Adventure & Interactive Story

**ประยุกต์ใช้ Chatbot เพื่อสร้างเกมและ Interactive Applications**

1. หลักการออกแบบ Text Adventure
2. การสร้างเรื่องราวแบบ Branching
3. การใช้ Choices เพื่อกำหนดเส้นทาง
4. การเก็บสถานะและความคืบหน้าของผู้เล่น
5. การสร้างระบบคะแนนและ Achievement
6. การสุ่มเหตุการณ์และข้อความ
7. การออกแบบเกมที่มีหลายฉาก
8. การใช้ Conditional Conversation เพื่อควบคุมเนื้อเรื่อง
9. การจัดการ State และ Progress ของผู้เล่น
10. การนำ Chatbot มาประยุกต์ใช้กับ Edutainment

## Module 8: LINE Integration with ngrok

**เชื่อมต่อ WAYOBOT กับ LINE Messaging Platform**

1. รู้จัก LINE Messaging API
2. การสร้าง LINE Official Account
3. การตั้งค่า LINE Developers
4. การสร้าง Channel Access Token และ Channel Secret
5. การเชื่อมต่อ WAYOBOT กับ LINE
6. การใช้ ngrok เพื่อเปิด Local Server สู่ Internet
7. การตั้งค่า Webhook URL
8. การทดสอบ Chatbot ผ่าน LINE จริง
9. การตรวจสอบและแก้ไขปัญหา Webhook และ Connection
10. การทำความเข้าใจข้อจำกัดของ LINE Messaging API

## Module 9: Docker Deployment

**นำ Chatbot ไปติดตั้งและใช้งานบน Server จริง**

1. Docker คืออะไร
2. Container และ Image คืออะไร
3. การติดตั้ง Docker
4. การสร้าง WAYOBOT Container
5. การกำหนด Environment Variables
6. การจัดการ Persistent Storage
7. การใช้ Docker Compose
8. การตรวจสอบ Logs และแก้ไขปัญหา
9. การจัดการ Configuration สำหรับระบบ Production
10. การ Deploy Chatbot Server

## Module 10: Scheduled Tasks & Push Notification

**สร้างระบบแจ้งเตือนและระบบอัตโนมัติตามเวลา**

1. หลักการทำงานของ Scheduled Tasks
2. การกำหนดเวลาแจ้งเตือน
3. การใช้ Session Variables ร่วมกับระบบแจ้งเตือน
4. การสร้างระบบ Reminder
5. การส่ง LINE Push Message
6. การสร้างระบบแจ้งเตือนนัดหมาย
7. การจัดการเวลาและ Time Zone
8. การป้องกันการส่งข้อความซ้ำ
9. การจัดการสถานะการส่งข้อความและข้อผิดพลาด
10. เงื่อนไขสิทธิ์การส่งข้อความและโควตาตามประเภทบัญชี LINE

**Project A: Online Store Bot**

บอทร้านค้าออนไลน์ ประกอบด้วย Product Catalog, Shopping Cart, ระบบตรวจสอบข้อมูล และระบบแจ้งเตือน

**Project B: Text Adventure Bot**

เกม Interactive Story ประกอบด้วย Choices, Variables, Branching, Random Events และ Scoring
[Introduction to Story Script](https://github.com/wayobot/GetStarted/wiki/Introduction-to-Story-Script)

**Project C: Customer Service Bot**

ระบบบริการลูกค้า ประกอบด้วย FAQ, Context Inheritance, Context Reusability, Input Validation และ Reminder

---
