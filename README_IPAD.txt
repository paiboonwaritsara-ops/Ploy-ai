PLOY AI v0.0.3b | PLY-03B Data Transfer
แตก ZIP แล้วเลือกทั้ง 4 ไฟล์ อัปโหลดเข้า root GitHub Ploy-ai เดิม
Commit: feat(ploy): add portable local chat backup and restore (PLY-03B)
ไม่อัปเดต Cloudflare ตอนนี้. เก็บ v0.0.3 PATCH ฉบับเต็มไว้
บน PC: แตก v0.0.3 full PATCH แล้วนำ 4 ไฟล์จากชุดนี้ทับ root; คัดลอก index.html ไปทับ web/index.html ด้วยก่อน deploy ตาม DEPLOY_PLY03.txt (ใช้ Worker เดิม)
หลัง deploy: เปิด URL เดิมบน iPad ที่มีประวัติเดิม > ตั้งค่า > สำรอง / ย้ายแชท > ดาวน์โหลด JSON เก็บไว้ส่วนตัว แล้วนำเข้าใน PC หรือ Android รุ่นที่รองรับ; ห้ามนำ JSON ประวัติขึ้น GitHub. การนำเข้าแทนที่ทั้งหมดเมื่อยืนยันและสำรองข้อมูลปลายทางก่อน.
ตรวจรับ: ส่งแชทจำลอง, export, preview, cancel, import, reload, invalid JSON ไม่เปลี่ยนข้อมูล; ทดสอบ AI และ APK แยก. ไม่มีการเปลี่ยน Worker/Android/โควตา; AI ยังไม่ผ่านตรวจรับ.
