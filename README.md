# 📝 ระบบบันทึกกิจกรรมจิตอาสานักศึกษา (Student Activity Recorder)

ระบบเว็บแอปพลิเคชันสำหรับบันทึกข้อมูลการเข้าร่วมกิจกรรมจิตอาสาของนักศึกษา พัฒนาด้วย PHP และ MySQL โดยเน้นการใช้งานที่ง่ายและจัดการข้อมูลนักศึกษาโดยอัตโนมัติ

## ✨ คุณสมบัติของระบบ (Features)

**Smart Entry:** กรอกรหัสนักศึกษาและชื่อได้เลย ระบบจะตรวจสอบอัตโนมัติ:
    * กรณีนักศึกษาเก่า: ดึง ID เดิมมาใช้ทันที
    * กรณีนักศึกษาใหม่: เพิ่มรายชื่อลงฐานข้อมูลให้อัตโนมัติ แล้วบันทึกกิจกรรมต่อทันที
**Data Listing:** แสดงรายการกิจกรรมทั้งหมดแบบตาราง พร้อมชื่อนักศึกษา (ใช้ SQL JOIN)
**Delete:** ลบข้อมูลกิจกรรมที่ไม่ต้องการได้
**Responsive UI:** ออกแบบหน้าจอสวยงามด้วย Bootstrap 5 และ Google Fonts (Sarabun) รองรับการแสดงผลบนมือถือ

## 🛠️ เทคโนโลยีที่ใช้ (Tech Stack)

**Backend:** PHP (PDO Connection)
**Database:** MySQL
**Frontend:** Bootstrap 5, HTML5, CSS3
**Server Environment:** XAMPP (Apache, MySQL)

## 📂 โครงสร้างฐานข้อมูล (Database Schema)

ชื่อฐานข้อมูล: student_activity

**1. ตาราง students (เก็บข้อมูลนักศึกษา)**
id (INT, PK, Auto Increment)
student_code (VARCHAR) - รหัสนักศึกษา
fullname (VARCHAR) - ชื่อ-นามสกุล

**2. ตาราง activities (เก็บข้อมูลกิจกรรม)**
id (INT, PK, Auto Increment)
student_id (INT, FK) - เชื่อมโยงกับตาราง students
activity_name (VARCHAR) - ชื่อกิจกรรม
activity_date (DATE) - วันที่ทำกิจกรรม
hours (INT) - จำนวนชั่วโมง

## 🚀 วิธีการติดตั้งและใช้งาน (Installation)

1.  **ติดตั้งฐานข้อมูล:**
    * เปิด **phpMyAdmin** (http://localhost/phpmyadmin)
    * สร้างฐานข้อมูลใหม่ชื่อ student_activity
    * ไปที่เมนู **Import** และเลือกไฟล์ student_activity.sql ที่แนบมาในโฟลเดอร์นี้
    * กด **Go** เพื่อนำเข้าโครงสร้างตารางและข้อมูล

2.  **ติดตั้งไฟล์เว็บ:**
    * นำโฟลเดอร์โปรเจกต์ไปวางไว้ใน C:\xampp\htdocs\
    * ตรวจสอบไฟล์ db.php หากมีการตั้งรหัสผ่าน MySQL (ปกติ XAMPP ไม่ต้องแก้)

3.  **รันโปรแกรม:**
    * เปิดเบราว์เซอร์ไปที่ http://localhost/ชื่อโฟลเดอร์ของคุณ/
    * ใช้งานระบบได้ทันที

## 👥 ผู้จัดทำ (Contributors)

**1. [อลงกร ณัฐพูลวัฒน์]** - รหัสนักศึกษา: [664259031]
**หน้าที่:** พัฒนาหน้าเว็บไซต์ (Frontend)