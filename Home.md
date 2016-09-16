# ระบบรายงาน HOSxP ออนไลน์
พัฒนาด้วย Yii2 Framworks 
โดย ศูนย์คอมพิวเตอร์ รพ.ค่ายสุริยพงษ์ จ.น่าน

### การติดตั้ง
1. ลง Composer
2. เข้าไปที่โปรเจ็ค yiibasic ด้วย command line แล้วใช้คำสั่ง
composer update
3. ตั้งค่าการเชื่อมต่อกับฐานข้อมูล HOSxP
/yiibasic/config/db.php

### การเพิ่มเมนูรายงาน
1. เพิ่มชื่อรายงานและลิงค์
/yiibasic/themes/adminlte/layouts/left.php
2. เพิ่มไฟล์ที่ใช้การควบคุม(Controller) ในโฟลเดอร์
yiibasic/controllers/
มีไฟล์กรณีศึกษาให้แล้ว
4. เพิ่มกฎการอนุญาตโดยที่ล็อกอินเข้าระบบก่อนเท่านั้นในฟังก์ชั่น behaviors()
5. เพิ่มไฟล์แสดงผล(view) ในโฟลเดอร์
/yiibasic/views/สร้างโฟลเดอร์ที่เป็นชื่อเดียวกับไฟล์ Controller(เป็นตัวเล็ก)/index.php, ipdtop10.php, ...