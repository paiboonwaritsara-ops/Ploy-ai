PLOY AI v0.0.3a | PLY-03A
แตก ZIP ชุด iPad Ready เลือกทุกไฟล์ใน ZIP อัปโหลดไป root ของ GitHub Ploy-ai แล้ว Commit: feat(ploy): add deployment readiness diagnostics (PLY-03A)
ไม่อัปโหลด Cloudflare ตอนนี้ ไม่ต้องสร้าง Worker ใหม่
เมื่อได้ PC: ใช้ ZIP v0.0.3 ฉบับเต็มเป็นฐาน คัดลอกไฟล์ชุด iPad Ready ทับที่ root และคัดลอก index.html ใหม่นี้ทับ web/index.html ด้วย (Android build ใช้ web/index.html) ก่อน deploy ตาม DEPLOY_PLY03.txt เดิม ตรวจ footer เป็น v0.0.3a
ไม่มีการเปลี่ยน wrangler.jsonc, Worker, Android หรือ GitHub Actions. เก็บ ZIP v0.0.3 ฉบับเต็มไว้. ห้ามส่งรหัสส่วนตัวหรือ API Key ขึ้น GitHub.
