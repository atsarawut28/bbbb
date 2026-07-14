# ร้านครัวบ้านสวน — เว็บแอปสั่งอาหารออนไลน์ (เวอร์ชัน HTML ล้วน)

เวอร์ชันนี้เขียนด้วย **HTML + CSS + JavaScript ธรรมดา** (ไม่มี framework, ไม่ต้อง build)
เชื่อมต่อฐานข้อมูลและระบบล็อกอินผ่าน **Supabase** โดยตรงผ่าน Supabase JS (โหลดจาก CDN)

## โครงสร้างไฟล์

```
restaurant-html/
├── index.html          → หน้าลูกค้า: ดูเมนู สั่งอาหาร
├── order.html           → ใบเสร็จ / ติดตามสถานะออเดอร์ (?id=xxx)
├── staff/
│   ├── login.html        → ล็อกอินพนักงาน
│   ├── dashboard.html     → จัดการออเดอร์
│   └── menu.html          → จัดการเมนู/หมวดหมู่
├── css/style.css        → ธีม Light Mode (เขียวใบเตย/ทองขมิ้น)
├── js/
│   ├── config.js          → ⚠️ ใส่ค่า Supabase URL/Key ตรงนี้
│   ├── index.js, order.js, login.js, dashboard.js, menu.js
└── supabase/schema.sql  → SQL สร้างตารางฐานข้อมูล
```

---

## ขั้นตอนที่ 1: ตั้งค่า Supabase

1. ไปที่ https://supabase.com สร้างโปรเจกต์ใหม่ (ฟรี)
2. **SQL Editor → New query** → คัดลอกทั้งหมดจาก `supabase/schema.sql` แล้วกด Run
3. สร้างบัญชีพนักงาน: **Authentication → Users → Add user** (ติ๊ก "Auto Confirm User")
   คัดลอก UUID แล้วรันใน SQL Editor:
   ```sql
   insert into profiles (id, full_name, role)
   values ('วาง-UUID-ตรงนี้', 'ชื่อพนักงาน', 'admin');
   ```
4. **Project Settings → API** คัดลอกค่า `Project URL` และ `anon public` key

## ขั้นตอนที่ 2: ใส่ค่า Supabase ในโค้ด

เปิดไฟล์ `js/config.js` แล้วแก้ไข 2 บรรทัดนี้:

```js
const SUPABASE_URL = 'https://xxxxxxxxxxxx.supabase.co';   // ใส่ Project URL ของคุณ
const SUPABASE_ANON_KEY = 'your-anon-public-key';           // ใส่ anon public key ของคุณ
```

> เนื่องจากเป็นเว็บไซต์แบบ static ไฟล์นี้จะถูกอัปโหลดขึ้น GitHub/Vercel ไปพร้อมกัน (anon key ออกแบบมาให้เปิดเผยต่อสาธารณะได้อยู่แล้ว ความปลอดภัยของข้อมูลถูกควบคุมด้วย RLS policies ในฐานข้อมูลแทน)

## ขั้นตอนที่ 3: ทดสอบในเครื่อง

เปิดไฟล์ `index.html` ด้วยเบราว์เซอร์ได้เลย หรือใช้เซิร์ฟเวอร์เล็ก ๆ เช่น:

```bash
cd restaurant-html
npx serve .
```

## ขั้นตอนที่ 4: อัปโหลดขึ้น GitHub (บัญชี Atsarawut)

```bash
cd restaurant-html
git init
git add .
git commit -m "Initial commit: restaurant ordering app (static HTML)"
git branch -M main

# สร้าง repo ใหม่บน https://github.com/new ภายใต้บัญชี Atsarawut ก่อน
git remote add origin https://github.com/Atsarawut/restaurant-app.git
git push -u origin main
```

## ขั้นตอนที่ 5: นำขึ้น Vercel

1. https://vercel.com → เข้าสู่ระบบด้วย GitHub (Atsarawut)
2. **Add New → Project** → เลือก repo ที่ push ไป
3. Vercel จะตรวจพบว่าเป็นเว็บไซต์ static โดยอัตโนมัติ (ไม่ต้องตั้งค่า Build Command ใด ๆ) → กด **Deploy**
4. ทุกครั้งที่ `git push` ขึ้น GitHub ใหม่ Vercel จะ deploy อัตโนมัติ

---

## การใช้งาน

- ลิงก์ลูกค้า: `https://your-site.vercel.app/`
- ลิงก์พนักงาน: `https://your-site.vercel.app/staff/login.html`

## ข้อควรทราบของเวอร์ชัน HTML ล้วน

- ไม่มี middleware ป้องกันเส้นทางฝั่งเซิร์ฟเวอร์เหมือนเวอร์ชัน Next.js — หน้า dashboard/menu เช็ก session ฝั่ง browser แล้ว redirect ไป login หากยังไม่ได้ล็อกอิน (เพียงพอเพราะข้อมูลจริงถูกป้องกันด้วย RLS policies ในฐานข้อมูลอยู่แล้ว)
- ปรับแต่งเมนู/ธีม/ข้อความ แก้ไขตรง ๆ ในไฟล์ HTML/CSS/JS ได้เลยไม่ต้อง build ใหม่
