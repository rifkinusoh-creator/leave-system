# ระบบบันทึกวันลาพนักงาน (GitHub + Firebase)

ไฟล์: `index.html` (หน้าเว็บ), `firestore.rules` (กติกาความปลอดภัย), `firebase.json`

## ตั้งค่า Firebase (ทำครั้งเดียว)
1. console.firebase.google.com → สร้างโปรเจกต์
2. **Authentication** → Get started → เปิด **Email/Password**
3. **Firestore Database** → Create database (production mode)
4. **Firestore → Rules** → วางเนื้อหาจาก `firestore.rules` แล้วกด Publish
5. **Project settings → Your apps → Web (</>)** → คัดลอก `firebaseConfig` ไปแทนที่ในบรรทัด `const firebaseConfig=...` ของ `index.html`

## สร้างผู้ดูแลคนแรก
1. Authentication → Users → **Add user** (อีเมลจริงของคุณ + รหัสผ่าน) แล้วคัดลอก **User UID**
2. Firestore → Start collection ชื่อ `admins` → Document ID = User UID นั้น → ใส่ field อะไรก็ได้ เช่น `role` = `admin`
3. เข้าสู่ระบบด้วยอีเมลนั้น จะเห็นส่วนผู้ดูแล สร้างบัญชีพนักงานได้ (ตั้งรหัสพนักงาน + รหัสผ่านเริ่มต้นให้แต่ละคน)

## ขึ้นเว็บ
**GitHub Pages:** push โฟลเดอร์นี้ขึ้น repo → Settings → Pages → Deploy from branch (main, root)
แล้วไปที่ Firebase Authentication → Settings → **Authorized domains** → เพิ่ม `ชื่อคุณ.github.io`

**หรือ Firebase Hosting:** `npm i -g firebase-tools && firebase login && firebase init` (เลือก Hosting + Firestore, ใช้ไฟล์เดิม) แล้ว `firebase deploy`

## หมายเหตุ
- รหัสพนักงานที่ไม่มี @ จะถูกแปลงเป็น `รหัส@leave.local` ภายใน (ไม่ใช่อีเมลจริง จึง **รีเซ็ตรหัสผ่านทางอีเมลไม่ได้**) พนักงานเปลี่ยนรหัสของตัวเองได้ในแอป ถ้าลืมให้ใช้อีเมลจริงแทนรหัสพนักงาน
- `firebaseConfig` ไม่ใช่ความลับ ความปลอดภัยอยู่ที่ `firestore.rules`
- ระบบตรวจโควตา (AL/MC/BUSL) ฝั่งหน้าเว็บ พนักงานที่เชี่ยวชาญเทคนิคอาจเขียนข้อมูลเลี่ยงได้ ถ้าต้องการเข้มกว่านี้ต้องเพิ่ม Cloud Functions
