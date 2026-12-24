PLOY AI v0.0.3 | PLY-03 Free AI Brain
อ่าน DEPLOY_PLY03.txt ก่อน: การ deploy รุ่นนี้ต้องใช้ Wrangler ไม่ใช่ static upload. APK ยังคงออฟไลน์. ด้านล่างเป็นคู่มือ v0.0.2a สำหรับ Android และข้อจำกัดเดิมเท่านั้น.

PLOY AI v0.0.2a | PLY-02 Chat Recovery & Android UI
ฐาน: v0.0.2 (ใช้ localStorage keys เดิม)
โหมด: จำลอง ไม่เชื่อม AI ไม่ขอสิทธิ์อินเทอร์เน็ต/กล้อง/ไมค์บน Android
WEB: อัปโหลดเฉพาะ index.html หรือ WEB ZIP ไปยัง Cloudflare Pages Direct Upload; ถ้าใช้ Git integration เดิม ให้ตั้ง output directory เป็น web และไม่ใช้ build command. URL จริงจะแสดงหลัง deploy สำเร็จ. ทดสอบใน Chrome ไม่ใช่ preview ChatGPT. เว็บที่เผยแพร่สาธารณะมีแต่ UI และภาพ ไม่มีข้อมูลแชทของผู้ใช้รวมอยู่ในไฟล์.
ANDROID: อัปโหลด PATCH ทั้งชุดรวม .github/workflows ไป repository เดิม (อย่าลืมไฟล์ซ่อน). Actions > Build PLOY AI Android debug APK > Run workflow. ตรวจโควตา Actions ก่อนรัน; ถ้าหมดไม่ซื้อเพิ่ม. ดาวน์โหลด artifact เมื่อผ่าน แตก ZIP แล้วติดตั้ง app-debug.apk บน OPPO จากแหล่งของตนเองเท่านั้น. APK debug ไม่ใช่ release. การ build บน runner ใหม่อาจใช้คีย์ debug คนละชุด ทำให้อัปเดต APK ทับรุ่นเดิมไม่ได้ ต้องเตรียม signing key ส่วนตัวที่เก็บปลอดภัยก่อนอัปเดตระยะยาว อย่าลบแอปหากยังไม่ได้สำรองข้อมูล. หากมี Android Studio: เปิด android; ต้องมี Gradle 8.9, JDK 17 และ SDK 35; ใช้ gradle -p android :app:assembleDebug จาก root. ยังไม่มี wrapper; workflow ติดตั้ง Gradle ให้. ไม่ได้ build APK ในสภาพแวดล้อมนี้. ไม่ได้ทดสอบบน Android จริง.
ข้อมูลแชทแยกตาม origin/เบราว์เซอร์และ WebView; ไม่ซิงก์ ไม่ล้างข้อมูลแอปถ้าต้องการเก็บประวัติ. Android ไม่ให้สิทธิ์สำรองระบบอัตโนมัติ. การเปลี่ยนลิงก์/ติดตั้งใหม่อาจไม่เห็นประวัติเดิม. การเก็บ localStorage ไม่ใช่ระบบเข้ารหัสหรือความจำระยะยาว.
ตรวจรับ: JS diagnostic หาย; หน้าแรก/แชท/เมนู; ส่งข้อความจำลอง; สร้าง เปลี่ยนชื่อ สลับ ลบยืนยัน; reload ประวัติ; รูปเต็มตัวและย่อ; ปุ่มสมองจำลอง; API เสียเงินล็อก; ทดสอบบน Chrome และ Android จริง. ไม่ผ่านให้คง PLY-02.
