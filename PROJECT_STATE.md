# PLOY AI PROJECT 109 — v0.0.3 PLY-03
- Base v0.0.2a preserved; user authorized beginning PLY-03 after showing real HTTPS demo send and avatar. PLY-02 only 4/10 confirmed, remaining checks and APK pending.
- Live URL confirmed by user screenshot: https://ploy-ai.paiboonwaritsara.workers.dev/ (v0.0.2a, not updated by assistant).
- v0.0.3 patch: same-origin Workers AI Gemma 4, server secret, 20 requests/day UTC durable quota, default off, free-plan confirmation required. No paid API, Plus, Ollama or Android network enabled.
- See DEPLOY_PLY03.txt and TEST_REPORT.txt. No live AI inference/deploy or APK build performed.
- Roadmap PLY-01–16 remains as previously agreed. Do not start PLY-04 until PLY-03 and remaining PLY-02 web acceptance complete; APK tracked separately.

## v0.0.3a — PLY-03A Deployment Readiness
- ยังไม่เปิด PLY-04; เพิ่มหน้าตรวจความพร้อมและตรวจการตอบของ /api/unlock โดยไม่ส่งรหัสหรือแชท ไม่เรียกโมเดล
- ล็อกตัวเลือก Plus/Ollama จนกว่าจะเชื่อมจริง; ไม่มีการเปลี่ยน Worker หรือฐานประวัติ
- อัปโหลดชุด iPad Ready ที่ root ของ GitHub เท่านั้น; เก็บ ZIP v0.0.3 เต็มไว้ เมื่อทำบน PC ให้คัดลอก index.html รุ่นล่าสุดไปแทน web/index.html ด้วยก่อน deploy และรักษาโฟลเดอร์อื่น/ไฟล์ซ่อน
- Live URL เดิมยัง v0.0.2a ตามการยืนยันล่าสุด; ไม่ deploy จากแชท

## v0.0.3b — PLY-03B Data Transfer
- ผู้ใช้ยืนยันผ่านขั้นตอน v0.0.3a (การอัปโหลด GitHub); ไม่ใช่การตรวจรับ AI จริงหรือ APK
- เพิ่มส่งออก/นำเข้าประวัติ JSON แบบ local-only, preview, explicit replace, schema validation, ไม่รวมรหัสหรือ settings; รักษา key เดิม
- iPad Ready root only; ไม่ deploy Cloudflare ตอนนี้. บน PC ใช้ v0.0.3 full PATCH + ไฟล์ชุด v0.0.3b ล่าสุดทับ root และ web/index.html ตามคู่มือ
- Live URL ยังเป็น v0.0.2a ตามหลักฐานล่าสุด. ฟีเจอร์ backup จะใช้กับประวัติเก่าบน iPad ได้หลัง deploy รุ่นใหม่ที่ origin เดิมและเปิดบน iPad เดิมก่อนย้าย. PLY-02/03 ยังรอตรวจรับจริง, APK แยก, PLY-04 ยังไม่เริ่ม.

## v0.0.3c — PLY-03C PC Integration
- รวม v0.0.3 full + UI/data transfer v0.0.3b; root/web ตรงกัน, Android versionCode 5 และ versionName 0.0.3c; ชื่อ artifact อัปเดต. Worker/โควตาเดิมไม่แก้.
- เพิ่ม tools/preflight.mjs และ PC_START.txt. ค่า FREE_PLAN_CONFIRMED=no. ไม่ deploy/เรียก AI/Build APK จากแชท.
- v0.0.3b ยังไม่ยืนยันอัปโหลดหรือใช้งานจริง; PLY-03C เตรียมชุดแล้ว รอติดตั้ง PC. เว็บล่าสุดที่ผู้ใช้ยืนยัน v0.0.2a. PLY-02 4/10 ตามภาพล่าสุด; PLY-03D และ APK รอตรวจรับ.
- iPad Ready มีเพียง 4 ไฟล์ root; ไม่ใช้ deploy. ชุด PC Full เป็นฐานรวมล่าสุด.

## v0.0.3d — PLY-03D Android AI Link
- Android-first ตามผู้ใช้ยืนยัน: OPPO Reno 12 5G เป็นเครื่องหลัก PC ใช้ build/deploy.
- เพิ่ม INTERNET ให้ APK พร้อม allowlist เฉพาะ Worker /api/unlock และ /api/chat; UI ในเครื่องเดิม; CORS จำกัด appassets origin และคง token/20 requests/day/free-plan gate. ไม่มี auto enable, token ไม่เก็บในประวัติ. เพิ่มคำเตือนข้อมูลส่ง Cloudflare.
- Node preflight 10/10, Worker mock tests 2/2; Chromium URL ถูกบล็อก จึงยังไม่มีผล browser integration รอบนี้. ไม่ build APK ไม่ deploy ไม่เรียกโมเดลจริง. PLY-02/03 ยังไม่ผ่านครบ. v0.0.3c เป็นฐานซอร์ส.
- iPad Ready 4 ไฟล์ root; PC Full รุ่น 0.0.3d สำหรับ build/deploy. เว็บไซต์ล่าสุดที่ยืนยัน v0.0.2a. PLY-04 ยังไม่เริ่ม.

## v0.0.3e — PLY-03E Face Call UI
- ผู้ใช้อนุมัติโหมดใบหน้าแบบวิดีโอคอลระดับภาพนิ่ง; Android-first. เพิ่มหน้า Face Call พร้อมภาพระยะใกล้จากตัวละครชุดเดิม สลับเต็มตัว/ใบหน้า/แชท ใช้ห้องและประวัติเดิม แสดงคำตอบจริงหรือจำลองตามสถานะเดิม. ไมค์ กล้อง เสียง และอนิเมชันยังไม่เปิด.
- Worker, token, quota, storage key และ API permissions ไม่เปลี่ยน; ไม่มีการเปิด AI หรือ deploy. APK ยังไม่ build. PLY-02/03 ยังรอตรวจรับจริง; PLY-04 ยังไม่เริ่ม.
- GitHub https://github.com/paiboonwaritsara-ops/Ploy-ai (Public ตามภาพ); Worker https://ploy-ai.paiboonwaritsara.workers.dev/ (v0.0.2a ล่าสุดที่ยืนยัน). ห้ามเก็บรหัสหรือประวัติใน GitHub.
- ตรวจ Node preflight 11/11, Worker mock 2/2, Chromium set_content 7/7 (393x873); HTTP navigation blocked; ไม่ได้ตรวจการบันทึกหลัง reload.

## v0.0.3f — PLY-03F VTuber Preview
- ฐาน v0.0.3e PC Full; ผู้ใช้ยืนยันหน้า GitHub Pages แสดง v0.0.3e แล้ว https://paiboonwaritsara-ops.github.io/Ploy-ai/ ใช้เป็นเว็บทดสอบ UI หลัก; Cloudflare ยัง v0.0.2a ล่าสุดที่ยืนยัน.
- เพิ่ม CSS idle motion ภาพเดิม, สวิตช์หยุดภาพ, reduced motion, ปุ่มคำทักทายก่อนนอนที่เตรียมไว้ (ไม่ใช่ AI ไม่บันทึกแชท), อ่านข้อความด้วยเสียงไทยในเครื่องเมื่อ browser รายงาน localService=true เท่านั้น. ยังไม่ใช่ rig/Live2D/กะพริบตา/lip sync; ไมค์และกล้องปิด.
- ตรวจ preflight 12/12, Worker mock 2/2, Chromium set_content 10/10 พร้อม storage จำลอง, voice mock 2/2. ยังไม่ทดสอบเสียงจริง, HTTPS รุ่นใหม่, reload จริง หรือ APK. ไม่ deploy ไม่เรียกโมเดล. PLY-03 และ PLY-02 ส่วนเหลือยังไม่ผ่าน; PLY-04 ยังไม่เริ่ม.
- iPad Ready 4 ไฟล์ root, PC Full รุ่น 0.0.3f เป็นฐานล่าสุด. Android-first.

## v0.0.3g — PLY-03G Live Call Preview
- ต่อจาก v0.0.3f PC Full; เพิ่มปุ่มโทรออกจาก Home และ Face Call, หน้ารอสาย 1.7 วินาที, รับสายอัตโนมัติจำลอง, คำทักทายที่เตรียมไว้, จับเวลาสาย, ยกเลิก/วางสาย; ออกจากหน้า/ซ่อนหน้าต่างแล้วหยุดสายและเสียง. เสียงรอสายจาก oscillator และเสียงรับสาย local Thai TTS เป็นตัวเลือกปิดไว้ก่อน. ไม่เปิดไมค์ กล้อง หรือบริการเสียเงิน. การส่งแชทเองยังใช้โหมดเดิมตามการตั้งค่า.
- ผู้ใช้ขอประเมินค่าใช้จ่ายเทียบ ChatGPT Plus ก่อนอนุมัติการจ่ายเพิ่มทุกครั้ง. Plus แบ่งสิทธิ์ได้เฉพาะแอปที่เข้าเงื่อนไข ไม่ถือว่า PLOY AI เชื่อมแล้ว; API billing แยก.
- ตรวจ preflight 13/13 (รวม Worker mock 2/2), Chromium UI 10/10 ด้วย set_content/storage mock; ไม่พบ network request ในชุดทดสอบ. ยังไม่ทดสอบเสียงจริง, APK, HTTPS รุ่นใหม่หรือ AI จริง. ไม่ deploy. PLY-02/03 ยังไม่ปิด; PLY-07 เสียงเต็มระบบยังไม่เริ่ม.
- GitHub Pages สำหรับ UI: https://paiboonwaritsara-ops.github.io/Ploy-ai/ (ต้องอัปโหลดก่อน); Cloudflare ยังไม่อัปเดต. Android-first; PC Full รุ่นนี้เป็นฐานล่าสุด, versionCode 9.

## v0.0.3h — PLY-03H Fullscreen Call
- ฐาน v0.0.3g PC Full; ผู้ใช้ขอซ่อน UI หลักขณะโทร ให้แสดงหน้ารอสายแยกเต็มพื้นที่เว็บ/แอป แล้วรับสายอัตโนมัติจำลองหลัง 1.7 วินาที แสดงใบหน้าใกล้ขึ้นและปุ่มวางสาย พร้อมข้อความและปุ่มเสียง/ขยับภาพเดิม. ใช้ modal dialog; วางสาย/ยกเลิก/Escape/ออกจากหน้าแล้วคืนหน้าก่อนโทร หยุดเสียงและตัวจับเวลา. แถบของเบราว์เซอร์หรือระบบอาจยังปรากฏ.
- Android-first; versionCode 10; root/web ตรงกัน; Worker, quota, storage keys, permissions เดิม. ไม่เปิดไมค์/กล้องหรือ AI อัตโนมัติ. ค่า API เพิ่ม 0 บาทในการทดสอบ; ประเมินเทียบ Plus ก่อนอนุมัติค่าใช้จ่าย.
- Preflight 14/14 (Worker mock 2/2); Chromium 11/11 ผ่านด้วย set_content และ localStorage จำลอง ที่ 393x873 และ desktop 1280x800; ไม่มี network request หรือ pageerror ในชุดทดสอบ. ยังไม่ได้ deploy, APK build, เสียงจริง, การเชื่อม AI หรือทดสอบมือถือจริง. PLY-02/03 ยังไม่ปิด; PLY-04 ยังไม่เริ่ม.
- iPad Ready 4 ไฟล์ root; PC Full เป็นฐานล่าสุด. GitHub Pages https://paiboonwaritsara-ops.github.io/Ploy-ai/ หลังอัปโหลดและ build ผ่าน. Cloudflare ยังเป็นรุ่นเดิมตามหลักฐานล่าสุด.

## v0.0.3i — PLY-03I Clean Call UI
- ผู้ใช้แสดงหน้ารับสาย v0.0.3h บน GitHub Pages และขอแถบควบคุมคล้าย LINE; อนุมัติเริ่มแพตช์ถัดไป. ปรับหน้ารับสายเป็นภาพใบหน้าใหญ่ ปุ่มกลม แชท/คำบรรยายเปิดตามต้องการ ซ่อนแถบอัตโนมัติ แต่คงปุ่มวางสาย. ไมค์/กล้องยังปิด.
- Preflight 15/15 (Worker mock 2/2), Chromium 13/13 ผ่านแบบ set_content/localStorage จำลอง; ไม่พบ network request ในชุดทดสอบ. ยังไม่ได้ deploy, APK build, AI จริงหรือทดสอบเครื่องจริง. PLY-02/03 ยังไม่ปิด; PLY-04 ยังไม่เริ่ม.
- Android-first; versionCode 11; root/web ตรงกัน. iPad Ready 4 ไฟล์ root; PC Full เป็นฐานล่าสุด. GitHub Pages ทดสอบ UI หลัง build; Cloudflare ยังไม่อัปเดต.
- แนวทางกราฟิกที่เสนอ: เริ่มแยกชิ้นส่วนภาพและ custom 2D rig ฟรี; ประเมิน Live2D SDK และเงื่อนไข AI/chatbot ก่อนนำมาใช้หรือเผยแพร่; ยังไม่ได้ติดตั้งหรือผูก rig จริง. เปรียบเทียบค่าใช้จ่ายกับ Plus ก่อนอนุมัติ.

## v0.0.3j — PLY-03J PLOY Render Core 0.1
- ผู้ใช้อนุมัติเริ่ม Render Core แบบฟรี; ฐาน PC Full v0.0.3i. ใช้ภาพแม่หญิงระยะใกล้ที่สร้างล่าสุดเฉพาะหน้ารับสาย; ภาพเต็มตัวและระบบเดิมคงไว้. Canvas 2D warp เฉพาะดวงตา/ปาก (ไม่ใช่ rig แยกชั้นจริง), หรี่ตาอัตโนมัติ, ปุ่มทดสอบหน้า 2 วินาที, ขยับปากแบบจังหวะเมื่อ local Thai TTS เริ่มเล่น (ไม่ใช่ lip sync), หยุดเมื่อปิด motion/วางสาย/ซ่อนหน้า, เคารพ reduced motion. ไมค์/กล้องยังปิด.
- Preflight 16/16, Worker mock 2/2, Chromium 17/17 ด้วย set_content/localStorage mock เพราะ local HTTP ถูกบล็อก. ไม่พบ network request ในชุดทดสอบ; ไม่ deploy, ไม่ build APK, ไม่ทดสอบเสียงจริงหรือ OPPO. ค่า API ทดสอบ 0 บาท. PLY-02/03 ยังไม่ปิด, PLY-04 ยังไม่เริ่ม.
- Android-first, versionCode 12, iPad Ready 4 ไฟล์ root, PC Full ล่าสุด; GitHub Pages ทดสอบ UI หลัง deploy ที่ https://paiboonwaritsara-ops.github.io/Ploy-ai/?v=003j; Cloudflare ไม่อัปเดต. ต่อไปแยกชั้นใบหน้าและพัฒนา mouth shapes หลังตรวจรับ. ประเมินเทียบ Plus ก่อนจ่ายเพิ่ม.

## v0.0.3k — PLY-03K / RIG-02 Facial Layers (Render Core 0.2)
- ผู้ใช้ยืนยัน v0.0.3j ผ่านและอนุมัติเริ่มถัดไป; ไม่ได้หมายความว่า PLY-02/03 AI จริงหรือ APK ผ่าน. ใช้ PC Full v0.0.3j เป็นฐาน ไม่ย้อนรุ่น.
- แยกภาพตาซ้าย ตาขวา ปากเป็น cached Canvas 2D 3 ชั้นจากภาพเดิมและภาพฐาน (ไม่ใช่ภาพวาดแยกชั้นที่สร้างพื้นผิวส่วนถูกบังใหม่); renderer หน้าคอลใช้ compositing/warp จากชั้นที่แยกไว้. เพิ่ม Rig Lab จาก Home และเมนูมือถือ ทดลองสไลเดอร์แต่ละชั้นและคืนค่าปกติ; ค่าทดลองไม่กระทบสายหรือประวัติ.
- Preflight 17/17, Worker mocks 2/2, Chromium 24/24 (set_content + localStorage mock; HTTP localhost ถูกบล็อก); ตรวจพิกเซลว่าปรับแต่ละส่วนไม่เปลี่ยนพิกเซลนอกกรอบชั้นนั้น, regression call/chat/reduced motion; ไม่พบ HTTP requests ในชุดทดสอบ. ไม่ deploy, ไม่ build APK, ไม่เรียก AI จริง, ไม่ทดสอบ OPPO/FPS/เสียงจริง.
- Android-first; versionCode 13, versionName 0.0.3k, root/web เหมือนกัน. iPad Ready 4 ไฟล์ root; PC Full เป็นฐานล่าสุด. GitHub Pages ทดสอบหลังอัปโหลดและ Build ผ่าน https://paiboonwaritsara-ops.github.io/Ploy-ai/?v=003k ; Cloudflare ยังไม่อัปเดต.
- ถัดไป RIG-03 Mouth Shapes หลังตรวจรับ RIG-02; ยังไม่เริ่ม PLY-04, ระบบสมองและ APK ค้าง. งบ API 0 บาท; ประเมินเทียบ Plus ก่อนจ่ายเพิ่ม.


## v0.0.3l — PLY-03L / RIG-03 Mouth Shapes (Render Core 0.3)
- ฐาน PC Full v0.0.3k; ผู้ใช้ส่งภาพ Rig Lab บน iPad ยืนยันหน้าทดลองและค่าปรับตาซ้าย/ขวา 60%, ปาก 50% และอนุมัติเดินหน้า RIG-03; ยังไม่ถือว่าตรวจรับ RIG-02 ครบ (คืนค่า/โทร/วางสายรอยืนยันบนอุปกรณ์จริง).
- เพิ่มรูปปาก 7 แบบ ปกติ, ปิดปาก, อา, อี, อู, เอ, โอ ด้วยการ remap พิกเซลแนวนอน/แนวตั้งและวาดช่องปากแบบ stylized เฉพาะกรอบปากเดิม. เลือกทีละแบบใน Rig Lab; สลับรูปปากต่อเนื่อง 2.52 วินาทีด้วย easing; ปุ่มหยุด/รีเซ็ต/ออกจากหน้าและ reduced motion; หน้าคอลใช้ชุดรูปปากเดียวกันในโหมดทดสอบและขณะเสียง local TTS เล่น (รูปปากวนจำลอง ไม่ตรงพยางค์จริง). รักษาสไลเดอร์เดิม, ดวงตา, ระบบโทร, แชท, backup, Worker และสิทธิ์เดิม. ไม่มีไมค์/กล้องหรือบริการเสียเงินเพิ่ม.
- Preflight 18/18 รวม Worker mock 2/2; Chromium 37/37 (set_content + localStorage mock เนื่องจาก HTTP localhost ถูกบล็อก); รูปปากทุกแบบมีผลพิกเซลแตกต่างกันโดยไม่เปลี่ยนบริเวณนอกปาก, regression ตา/โทร/แชท, หยุดเมื่อออกจาก Lab, reduced motion, ไม่พบ HTTP requests ในชุดทดสอบ. ไม่ได้ deploy, build APK, ทดสอบ OPPO จริง, FPS, เสียงจริงหรือความเป็นธรรมชาติของรูปปาก.
- Android-first, versionCode 14, versionName 0.0.3l, root/web เหมือนกัน. iPad Ready 4 ไฟล์ root; PC Full เป็นฐานล่าสุด. ทดสอบ GitHub Pages หลัง build: https://paiboonwaritsara-ops.github.io/Ploy-ai/?v=003l ; Cloudflare ยังไม่ต้องอัปเดต.
- ถัดไป RIG-04 Expression หลังตรวจรับ; PLY-02/03 สมอง AI จริง/Android APK ยังไม่ครบ, PLY-04 ยังไม่เริ่ม. ค่า API 0 บาทในการทดสอบ; ประเมินเทียบ Plus ก่อนจ่ายเพิ่ม.

Commit: feat(ploy): add Thai vowel mouth shapes and animated preview (RIG-03)

## v0.0.3l1 — RIG-03A Mouth Layer Fix (Render Core 0.3.1)
- ฐาน v0.0.3l PC Full; ผู้ใช้ส่งภาพ Rig Lab รูปปาก อา/อี และหน้าคอลจริง แล้วแจ้งปากดูซ้อนและอนุมัติแก้ก่อน RIG-04. RIG-03 ยังรอตรวจรับความเป็นธรรมชาติและรูปปากอื่น ๆ; RIG-02 รายการค้างยังไม่ถือว่าผ่านทั้งหมด.
- ยกเลิกวิธีวาดช่องปากทับปากที่บิดแล้ว; ใช้ inverse raster sampling แยกเหนือ/ใต้แนวริมฝีปากจริง สร้างสีช่องปากเฉพาะช่องว่าง แล้วแทนพิกเซลกรอบปากทึบหนึ่งครั้ง; ขอบกรอบคงเดิม, ปรับความกว้าง/สี/การอ้าให้เบาลง; สไลเดอร์และหน้าคอลใช้ renderer เดียวกัน. เพิ่มภาพต้นฉบับเทียบรูปปากปัจจุบันใน Rig Lab. ไม่เปลี่ยนภาพตัวละคร ดวงตา การโทร ประวัติ Worker สิทธิ์หรือโควตา.
- Preflight 19/19 รวม Worker mocks 2/2. Chromium 37/37 regression + 3/3 invariant checks (กรอบคงเดิม, ทึบ, ไม่สะสมจากรูปปากก่อนหน้า). ใช้ set_content + localStorage mock หลัง local HTTP navigation ถูกบล็อก. ไม่พบ HTTP requests ใน regression. ไม่ได้ deploy, build APK, เรียก AI จริง, ทดสอบ OPPO/FPS/เสียงจริง. รูปปากยังเป็น raster deformation + ช่องปากวาดจำลอง ไม่ใช่ lip sync หรือ Live2D; ต้องตรวจความเป็นธรรมชาติจริง.
- Android-first; versionCode 15 / versionName 0.0.3l1; root/web ตรงกัน. iPad Ready 4 ไฟล์ root. GitHub Pages หลัง build: https://paiboonwaritsara-ops.github.io/Ploy-ai/?v=003l1 ; Cloudflare ยังไม่อัปเดต.
- ถัดไป RIG-04 Expression หลังตรวจรับแก้ปาก. PLY-02/03 สมอง AI จริง/APK ยังไม่ครบ, PLY-04 ยังไม่เริ่ม. ค่า API ในชุดทดสอบ 0 บาท.

Commit: fix(ploy): replace overlapping mouth layers with seam-based rendering (RIG-03A)

## v0.0.3m — RIG-04 Facial Expression (PLOY Render Core 0.4)
- ฐาน v0.0.3l1 PC Full; ผู้ใช้ยืนยันแพตช์แก้ปากซ้อนผ่านและอนุมัติ RIG-04. RIG-01 ผ่าน, RIG-02 ตรวจบางส่วน, RIG-03A ผ่านตามผู้ใช้; ไม่สรุปว่าตรวจ RIG-02/03 ทุกรายการหรือ PLY-02/03 AI จริงครบแล้ว.
- เพิ่ม 6 สีหน้าจำลอง ปกติ ยิ้ม หัวเราะ ครุ่นคิด ประหลาดใจ ผ่อนคลาย ด้วยการปรับคิ้ว/ตาและมุมปากในพื้นที่จำกัด; 240 ms easing; ปรับความเข้มใน Rig Lab; ปุ่มสีหน้าในหน้าคอลวน 6 แบบ; รีเซ็ตเมื่อปิด motion/วางสาย; เคารพ reduced motion. รูปปากที่เลือก/พูดจำลองยังเป็นตัวกำหนดช่องปาก; สีหน้าปรับมุมและความกว้างแบบจำกัดใน compositor เดิมเพียงครั้งเดียว ไม่วาดปากซ้อน. ไม่ใช่การวิเคราะห์อารมณ์ AI หรือเสียงหัวเราะจริง.
- Preflight 20/20 รวม Worker mock 2/2; Chromium 50/50 (393x873, set_content + localStorage mock; HTTP localhost ถูกบล็อก); ทดสอบกราฟิก 6 สีหน้า distinct และคงพิกเซลนอกพื้นที่ใบหน้าที่อนุญาต, การรวมรูปปาก, reset, call, reduced motion และ regression; ไม่พบ HTTP requests/page errors ในชุดทดสอบ. ไม่ได้ deploy, build APK, เรียก AI, วัด FPS หรือทดสอบ OPPO จริง; ความเป็นธรรมชาติรอผู้ใช้ตรวจรับ.
- Android-first, versionCode 16 / versionName 0.0.3m; root/web เหมือนกัน. iPad Ready 4 ไฟล์ root; PC Full เป็นฐานล่าสุด. GitHub Pages ทดสอบหลัง build: https://paiboonwaritsara-ops.github.io/Ploy-ai/?v=003m ; Cloudflare ยังไม่อัปเดต. ค่า API ทดสอบ 0 บาท; ประเมินเทียบ Plus ก่อนอนุมัติค่าใช้จ่าย.
- ถัดไป RIG-05 Head Motion หลังตรวจรับ RIG-04. PLY-02/03 สมอง AI จริง/APK ยังไม่ครบ, PLY-04 ยังไม่เริ่ม.

Commit: feat(ploy): add six facial expressions with single-mouth compositing (RIG-04)

## v0.0.3n — RIG-05 Head Motion (PLOY Render Core 0.5)
- Base v0.0.3m PC Full; user confirmed v0.0.3m passed, authorized RIG-05. RIG-04 accepted; RIG-02 partial acceptance remains recorded. PLY-02/03 live AI and APK acceptance not complete.
- Canvas inverse 2D warp of the composited face, bounded region x=20..529, y=0..325, feathered edges and fixed pixels outside; roll +/- ~6 degrees, simulated yaw and pitch. No separate mouth overlays; face and expression compositor preserved. These are approximate raster deformations, not 3D rotation.
- Rig Lab adds three signed sliders and reset, a local nod demo with 1700 ms duration, and mobile close-up preview. Call adds nod button, resets/stops on motion off or call end; respects reduced motion. No new AI, mic, camera or paid services. Android versionCode 17. Root/web UI identical.
- Preflight 21/21 (including Worker mock 2/2); new Chromium head tests 21/21 on final source, local set_content with mocked localStorage, no network. Existing regression suite passed 49 checks before execution timeout (last reduced-motion check not reached in that run); new head tests separately verify reduced-motion call and lab. Final minor mobile close-up UI change followed by successful head tests; full regression suite not rerun after this change. No deployment, actual APK, physical device, FPS, actual AI or live voice test. User acceptance of visual naturalness pending.
- GitHub Pages test after build: https://paiboonwaritsara-ops.github.io/Ploy-ai/?v=003n . iPad Ready four root files; PC Full keep for build/deploy. Cloudflare unchanged. Additional API spend 0 baht; compare paid options to Plus first. Android-first.
- Next RIG-06 hair motion after acceptance. No PLY-04 yet.

Commit: feat(ploy): add bounded 2D head motion and nod preview (RIG-05)

## v0.0.3n1 — RIG-05A Head Stabilizer (Render Core 0.5.1)
- Base v0.0.3n PC Full. User reports head nod looks stretched; RIG-05 not yet accepted visually. Replace scaling of central face with rigid 2D roll/translation (roll ~3.7 degrees, translations up to 5 px); feathered peripheral transition still deforms raster. Not a true head nod or 3D rotation. Preserve mouth, eyes, expressions, call lifecycle, reduced motion.
- Preflight 22/22 including Worker mock 2/2; Chromium head tests 22/22 and regression 50/50 using set_content/localStorage mock. No network in browser tests. No deployment, APK build, physical device/FPS, live AI/voice, or real persistence verification.
- Android versionCode 18, versionName 0.0.3n1; root/web identical. iPad Ready four root files; PC Full source. GitHub Pages test after build: https://paiboonwaritsara-ops.github.io/Ploy-ai/?v=003n1 ; Cloudflare unchanged. No additional API spend in testing. PLY-02/03 remain incomplete; PLY-04 not started.
- Revised user goal: Android-first AI VTuber tutor, watching PC work and giving Thai guidance. User accepts rear phone camera pointed at PC as an alternative to cross-device screen sharing. Proposed sequence: camera permission and local preview, explicit frame capture, secure vision-capable AI request with consent and quotas, Thai voice guidance, then optional continuous analysis after cost comparison with Plus and user approval. Rear camera is not implemented in this patch; no camera permission or upload added. Screen share remains optional later. Pause RIG-06 pending stable head rig and evaluation of true layered mesh. No paid service without approval.

Commit: fix(ploy): stabilize facial proportions during head motion (RIG-05A)

## v0.0.3o — VIS-01 Rear Camera in Call
- User approved Live Vision Tutor using phone rear camera while in LINE-style call with avatar visible, pointed at PC. Base v0.0.3n1; visual naturalness/head fix still awaiting explicit acceptance. RIG-06 paused; no live AI or PLY-04 acceptance.
- Local preview inset and camera toggle/close; request exact environment facing mode with no audio; no front fallback, no AI analysis, no capture/export/upload or recording. Tracks stop on hangup, close, pagehide, hidden and late permission result; camera button explicitly initiated by user. Android CAMERA optional hardware, runtime permission only, video-only appassets origin allowlist; no RECORD_AUDIO. Android v19, UI root/web identical. Native changes not compiled or tested.
- Preflight 23/23 including Worker mock 2/2; Chromium camera mock 12/12 with canvas stream, mocked secure context and localStorage; HTTPS navigation blocked. No new outbound requests/JS errors in test; no full rig regression rerun. No real camera, FPS, deploy or APK. API cost in test 0; paid services require approval after comparing Plus.
- GitHub Pages after successful build https://paiboonwaritsara-ops.github.io/Ploy-ai/?v=003o ; Cloudflare unchanged. Next VIS-02 explicit local frame capture after device acceptance, then VIS-03 consent + vision AI.
Commit: feat(ploy): add private rear camera preview during calls (VIS-01)

## v0.0.3p — VIS-02 Frame Capture
- ผู้ใช้ยืนยัน v0.0.3o ผ่าน; VIS-01 ตรวจรับตามผู้ใช้ ไม่ใช่ PLY-03 AI/APK ผ่าน. ฐาน v0.0.3o PC Full.
- เพิ่มปุ่มจับภาพในหน้าต่างกล้องระหว่างสาย, ภาพนิ่งบน canvas หนึ่งภาพใน RAM, แสดงขนาดจริง จำกัดด้านยาว 1280 px ไม่ upscale, ถ่ายใหม่/ลบภาพกลับภาพสด. กล้องยังเปิดขณะดูภาพนิ่งและแจ้งชัดเจน; ปิดกล้อง/วางสาย/ซ่อนหน้าแล้วล้าง canvas และหยุด tracks. ไม่บันทึกไฟล์/ประวัติ/ส่งภาพหรือเรียก AI. ไม่มี permission ใหม่; Worker ไม่แก้.
- Preflight 24/24 รวม Worker mock 2/2; Chromium camera/frame mock 18/18 ด้วย synthetic canvas stream, secure-context/localStorage mock, no outgoing requests. Full rig regression, physical camera/OPPO, deployment, APK and actual AI not tested. Android versionCode 20; root/web identical. ค่า API ทดสอบ 0 บาท.
- iPad Ready 4 ไฟล์ root; PC Full สำหรับ build/deploy. GitHub Pages หลัง build https://paiboonwaritsara-ops.github.io/Ploy-ai/?v=003p ; Cloudflare ไม่อัปเดต. Next VIS-03 vision AI consent/quota/cost review before paid service. RIG-06 paused, PLY-02/03 not complete; PLY-04 not started.
Commit: feat(ploy): add private in-call frame capture and review (VIS-02)

## v0.0.3q — VIS-03A Smart Live Vision (2026-12-24)
- User chose Smart Live Vision as default; Android-first, rear camera during Face Call; additional budget 0 THB; compare any paid option with existing Plus before approval.
- Base: v0.0.3p; VIS-01 user accepted, VIS-02 not explicitly accepted yet. Preserve prior graphics, call, chat and capture. RIG-06 paused. PLY-03 actual AI not accepted.
- Smart compares 32x24 RGB samples locally every 1s while live camera is active; threshold 0.12 normalized mean difference for 2 samples; suggests capture, never auto uploads. Eco disables sampling. These are experimental defaults, not semantic change detection. Camera ideal 1280x720, capture max long edge 1280.
- Manual image question: capture, review, type question, explicit send. Only hosted Worker or APK; unlock must advertise vision support. /api/vision uses shared 20 requests/day UTC with chat, auth and body cap, no fallback; VISION_ENABLED=no by default. Gemma 4 image_url message format is provisional until a real invocation succeeds. No external image URLs or automatic retry. No image persisted by app. In-flight request abort stops waiting, does not guarantee cancellation at server. Cloudflare provider data terms apply. No AI invoked in tests.
- Test results: preflight 25/25, Worker mock 3/3, Chromium synthetic camera/UI 25/25. No real camera, Android APK, Cloudflare deployment, model inference, or full graphics regression tested. VIS-02 and VIS-03A wait for user acceptance; VIS-03B real inference verification on Free account next. Smart auto transmission remains off until explicit per-call consent, measured quota, and a further tested patch.
- Before deploy: verify actual Workers plan Free (FREE_PLAN_CONFIRMED=no initially), set secret PLOY_ACCESS_TOKEN privately. Leave VISION_ENABLED=no until ready for a controlled test after consent. Verify image payload model schema on actual account and monitor dashboard usage; no Plus/API paid service enabled. GitHub Pages is UI-only; Cloudflare remains at older version until full deploy. Public repo: never commit private images, chat backups or tokens.
- Docs: https://developers.cloudflare.com/workers-ai/models/gemma-4-26b-a4b-it/ ; https://developers.cloudflare.com/changelog/post/2026-07-28-models-require-workers-paid/ ; https://developers.cloudflare.com/workers-ai/platform/pricing/ .

Commit: feat(ploy): add smart local vision and guarded image question endpoint (VIS-03A)

## v0.0.3r — VIS-03B Vision AI Integration Readiness
PLOY AI v0.0.3r | VIS-03B Vision AI Integration Readiness
ฐาน v0.0.3q PC Full; คง Smart/Eco, กล้อง, frame capture, call, rig และแชทเดิม. VIS-01 ผู้ใช้ตรวจรับแล้ว; VIS-02/03A ยังไม่มีการยืนยันครบ. PLY-03 AI จริงยังรอ Deploy.
เพิ่มหน้า ตรวจความพร้อม > Vision AI: ภาพวงกลมแดงซ้าย สี่เหลี่ยมน้ำเงินขวา สร้างด้วย Canvas ในเครื่อง; ไม่ใช้กล้อง/ข้อมูลส่วนตัว. ปลดล็อกใน Worker หรือ APK ก่อน ตรวจรุ่น 0.0.3r + Vision flag + โควตาคงเหลือผ่าน /api/unlock (อ่านเท่านั้น ไม่เรียกโมเดล). ต้องติ๊กยืนยันก่อนส่งภาพหนึ่งครั้ง; ส่งแล้วต้องตรวจสถานะและติ๊กใหม่; ไม่ retry อัตโนมัติ. แสดงเวลาตอบกลับจริงฝั่ง client และจำนวนคำขอแอปเหลือ, ไม่ใช่ Neurons. คำตอบต้องตรวจความถูกต้องด้วยตนเอง. การหยุดรอไม่ได้รับประกันยกเลิก inference ที่ส่งไปแล้ว. ล็อก/ปิด Cloud/ซ่อนหน้าล้าง consent.
Worker quota อ่านสถานะโดย GET ภายใน Durable Object โดยไม่เพิ่ม counter; คงเพดานรวม 20 ครั้ง/วัน UTC; นับก่อนเรียกโมเดลรวมคำขอที่ล้มเหลว. ถ้าโมเดลต้องใช้ Paid ให้แสดงข้อผิดพลาด ไม่อัปเกรด/ไม่ fallback. FREE_PLAN_CONFIRMED=no, VISION_ENABLED=no คงเดิม. แผน Free ต้องยืนยันด้วยตนเอง ไม่ได้ตรวจ Billing API. ค่า Neurons ดู Dashboard ของบัญชีจริง, ไม่ใช้จำนวนคำขอแทนยอดค่าใช้จ่าย. ใช้ Free เท่านั้น; ประเมินเทียบ Plus ก่อนจ่าย.
Android versionCode 22; versionName 0.0.3r; root/web เหมือนกัน. ไม่เพิ่ม permission. GitHub Pages ใช้ทดสอบ UI เท่านั้น: https://paiboonwaritsara-ops.github.io/Ploy-ai/?v=003r . Cloudflare ยังไม่อัปเดต. ไม่มีการเรียก AI จริง, deploy, ทดสอบกล้องจริง, APK, หรือ full graphics regression. ทดสอบ mock preflight 26/26, Worker 4/4, Vision Lab 14/14, Smart camera 25/25 (ก่อนปรับ CSS disabled เล็กน้อย; Lab ตรวจซ้ำหลังปรับ). งบ API ทดสอบ 0 บาท.
ถัดไป: VIS-03B ตรวจ inference จริงผ่าน Worker Free เมื่อ PC พร้อม, ตรวจคำตอบและ latency, วัด Neurons จาก Dashboard ก่อนเปิด VIS-04 ข้อความ/เสียง; Smart auto-upload ยังปิด, RIG-06 พัก. ไม่ถือว่าผ่าน PLY-03 หรือ VIS-03B จริง. ไม่แทรก N-ORIGIN.
Commit: feat(ploy): add consent-gated vision diagnostic and read-only quota status (VIS-03B)

## v0.0.3t — RIG-L07 VTuber Call Integration (2026-12-24)
ฐานแอป v0.0.3r ที่ผู้ใช้ตรวจรับ UI และ Layer Rig V9 (V8 ผู้ใช้ยืนยันผ่าน; V9 แสดงผลและวัดรอบวาดบน iPad 24 รอบ/วินาทีใน High แต่ยังไม่ตรวจครบ). เลือกชื่อ v0.0.3t เพื่อไม่ทับงาน VIS-03C v0.0.3s ที่ยังไม่ส่งมอบ; พัก VIS-03C และไม่รวมการเปลี่ยนแปลงที่ยังไม่ได้ตรวจรับนั้น. รวม renderer V9 ไว้ใน index.html (Shadow DOM, โหลด asset เมื่อรับสาย) และรักษา Rig Lab เดิม. หน้าคอลแสดงเฉพาะรวม 5 ชั้น+seam+stability; หยุด renderer เก่าเมื่อ V9 พร้อม; มีภาพสำรองเดิมถ้าโหลดไม่ได้. ปุ่มสีหน้า พยักหน้า ทดลองปาก, Auto/High/Balanced/Eco, รอบวาด Canvas และเสียงตัวอย่างอังกฤษในเครื่องซึ่งขยับปากตามระดับเสียง (ไม่ใช่ phoneme). เสียง TTS ไทยเดิมใช้ local voice เท่านั้นและรูปปากจำลอง ไม่ได้วิเคราะห์ waveform ของ TTS. ไม่เปิดไมค์. หยุดการเคลื่อนไหวและเสียงเมื่อวางสาย/ซ่อนหน้า; กล้องหลัง, frame capture, Smart/Eco, chat และ Vision Lab คงไว้. ไม่เรียก AI อัตโนมัติ. FREE_PLAN_CONFIRMED=no และ VISION_ENABLED=no ยังเดิม; version Worker เปลี่ยนเพื่อให้ diagnostic ตรงกันเท่านั้น. Android versionCode 23; ไม่เพิ่ม permission; root/web เหมือนกัน.
ทดสอบ Chromium (mock storage/camera, no outbound requests): integration 18/18, Smart Vision 25/25, Vision Lab 14/14 (mock fetch), preflight 26/26 รวม Worker mock 4/4. ไม่ได้รัน 123 รายการ V9 standalone ซ้ำทั้งชุด; ไม่ได้ตรวจ full legacy rig regression, กล้อง/เสียงบนเครื่องจริง, FPS Android, APK, Deploy, หรือ inference จริง. ค่า API 0 บาท. ภาพหน้าคอลใช้กล้องสังเคราะห์ และ Eco ภาพมีความละเอียดลดลง. รุ่นนี้เป็น prototype 2D raster warp ไม่ใช่คุณภาพ Live2D มืออาชีพ. ผู้ใช้ยังรายงานความไม่เป็นธรรมชาติ; ไม่ปิดงานคุณภาพกราฟิก. แผน Phase II วาดแยกชิ้นส่วนละเอียดและสร้าง rig/keyforms, Phase III ปรับ animation/viseme และ performance. สมองพักรอ PC ตามคำสั่งเดิม; จากนั้นพัฒนาคู่กราฟิกได้เมื่ออนุมัติ; ประเมินงบเทียบ Plus ก่อนจ่าย. PLY-03 ยังไม่ปิด.
GitHub Pages UI หลัง build https://paiboonwaritsara-ops.github.io/Ploy-ai/?v=003t ; iPad Ready 4 ไฟล์ root; Cloudflare ไม่อัปเดตตอนนี้. Next: ตรวจรับหน้าคอลบนมือถือจริง จากนั้น Phase II โมเดล 2D และ PC setup/AI ที่พักไว้.
Commit: feat(ploy): integrate Layer Rig V9 into private video call (RIG-L07)
