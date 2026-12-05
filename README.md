# Coach Dream · แอปลูกเทรนออนไลน์

หน้าแอปสำหรับลูกเทรนออนไลน์ เปิดจากริชเมนู LINE OA ของ Coach Dream Project
หน้าแอปอยู่บน GitHub Pages ส่วนข้อมูลทั้งหมดอยู่ใน Google Sheet ผ่าน Google Apps Script

## ไฟล์ใน repository

| ไฟล์ | ใช้ทำอะไร |
|---|---|
| `index.html` | หน้าแอป (หน้าหลัก · โปรแกรม · อาหาร · คลังท่า · ความคืบหน้า · เช็กอิน) |
| `manifest.webmanifest`, `icon-192.png`, `icon-512.png` | ไอคอนเมื่อลูกเทรนกด "เพิ่มไปยังหน้าจอหลัก" |

ไม่มีข้อมูลลูกเทรน token หรือรหัสใด ๆ อยู่ใน repository นี้

## ติดตั้งครั้งแรก

1. **เปิด GitHub Pages:** Settings › Pages › Source = Deploy from a branch › Branch = `main` / `(root)` › Save
   ลิงก์หน้าแอปคือ `https://pongsaton10081998-spec.github.io/coach-dream-app/`
   (แยก repository จากเว็บไซต์ coachdream เพื่อให้ไอคอนบนหน้าจอหลักไม่ซ้อนกับเว็บไซต์)
2. **อัปเดต Apps Script:** วางไฟล์ CoachDream_LINE_Webhook.gs (เก็บไว้ในเครื่องโค้ช ไม่อัปขึ้น GitHub) แทนโค้ดเดิม แล้ว Deploy › Manage deployments › ✏️ › New version
3. **ตั้งลิงก์หน้าแอป:** ใน Sheet "Coach Dream LINE" กดเมนู Coach Dream LINE › **8) ตั้งลิงก์หน้าแอป (GitHub Pages)** แล้ววางลิงก์จากข้อ 1
4. **ทดสอบ:** ใน LINE กด "โปรแกรมวันนี้" แล้วกดปุ่มที่บอทส่งมา หน้าแอปจะเปิดจาก github.io

## ทำงานอย่างไร

- ปุ่มใน LINE ส่งลิงก์ `index.html?t=<token ของลูกเทรน>&v=<หน้า>&api=<ลิงก์ Apps Script>`
- หน้าแอปจำ token และลิงก์ระบบไว้ในเครื่อง ครั้งต่อไปเปิดจากไอคอนบนหน้าจอหลักได้เลย
- หน้าแอปส่งคำสั่งไปที่ Apps Script (`?api=1`) แล้ว Apps Script อ่าน/เขียน Google Sheet ของลูกเทรน
- ถ้าอยากกลับไปใช้หน้าแอปบน Apps Script: กดเมนู 8) แล้วเว้นช่องว่างกด OK

## อัปเดตแอป

- แก้หน้าแอป: แก้ `index.html` ใน GitHub แล้ว Commit (หน้าเว็บอัปเดตเองภายใน 1–2 นาที)
- แก้สคริปต์: แก้ใน Apps Script แล้ว Deploy เป็น New version

---
Coach Dream Project · STRONGER • SMARTER • BETTER
