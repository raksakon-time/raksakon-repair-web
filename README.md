# ระบบแจ้งซ่อม รพ.รักษ์สกล

หน้าเว็บ (`index.html`) อยู่บน GitHub Pages ส่วนข้อมูลเก็บใน Google Sheets ผ่าน Google Apps Script

## การทำงาน

```
มือถือ / คอมพิวเตอร์ ──► GitHub Pages (index.html)
                              │  fetch POST {action, args}
                              ▼
                     Apps Script Web app (Code.gs → doPost)
                              │
              Google Sheets (Data) · Google Drive (รูป) · Telegram
```

## ตั้งค่าครั้งแรก

1. **Apps Script**: วาง `Code.gs` (ฉบับที่มีฟังก์ชัน `doPost`) ในโปรเจกต์ Apps Script
   ไฟล์นี้ไม่อยู่ใน repo เพราะมี Telegram token และรหัสผู้ดูแล
2. Deploy → Manage deployments → แก้ไข → Version: **New version**
   - Execute as: **Me**
   - Who has access: **Anyone**
3. คัดลอก Web app URL (ลงท้ายด้วย `/exec`) มาใส่ที่ `API_URL` ใน `index.html`
4. Settings → Pages → Source: **Deploy from a branch** → `main` / `/ (root)`

## อัปเดตหน้าเว็บ

แก้ `index.html` แล้ว commit เข้า `main` GitHub Pages จะอัปเดตเองภายใน 1–2 นาที
ถ้าแก้ `Code.gs` ต้อง Deploy เป็น New version ใน Apps Script ทุกครั้ง

> ห้าม commit Telegram token หรือรหัสผ่านลง repo นี้ เพราะ repo เป็นสาธารณะ
