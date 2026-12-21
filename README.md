# สมุดสลิป

## อัปขึ้น GitHub
สร้าง repo เปล่า (แนะนำ Private) แล้วรันในโฟลเดอร์นี้

    git init
    git add .
    git commit -m "first version"
    git branch -M main
    git remote add origin https://github.com/USERNAME/REPO.git
    git push -u origin main

## เอา APK
แท็บ Actions > Build APK > รอจนเสร็จ > ดาวน์โหลด slip-app-apk (แตก zip จะได้ app-debug.apk)

## หมายเหตุ
- ใส่ API key ในแอปเท่านั้น อย่าเขียนลงโค้ดหรือ commit
- เป็น APK แบบ debug สำหรับใช้เอง ลง Play Store ต้องเซ็นแบบ release
- ข้อมูลเก็บในเครื่อง ถอนการติดตั้งแล้วข้อมูลหาย
- debug APK ที่ build คนละรอบใช้กุญแจเซ็นต่างกัน อัปเดตทับอาจไม่ได้ และการถอนก่อนจะทำให้ข้อมูลหาย
