# GEMINI.md — คู่มือหลักสำหรับโปรเจกต์สร้างคลิปสั้นเล่าเรื่องด้วย AI (2D Vector Animation)

ไฟล์นี้เป็น **Master Template** ที่ใช้ร่วมกันได้กับทุกโปรเจกต์ทำคลิปสั้นเล่าเรื่องแนว 2D Vector Animation ด้วยโค้ด (`HyperFrames`) โดยแยก **เครื่องมือและมาตรฐานกลาง** ไว้ในไฟล์นี้ และแยก **โจทย์/ตัวละคร/เสียง/สคริปต์เฉพาะของแต่ละโปรเจกต์** ไว้ในโฟลเดอร์ `docs/`

> **การใช้ Skills:** ทุกครั้งที่ทำงานสร้าง แก้ไข ตรวจสอบ หรือเรนเดอร์วิดีโอในโปรเจกต์นี้ ให้เรียกใช้ global skills **`hyperframes`** และ **`hyperframes-cli`** ก่อนเสมอ (และใช้ **`media-use`** เฉพาะส่วน local audio mixing/normalization ภายใต้ข้อห้ามในหัวข้อ 7)

---

## 1. กฎบังคับแรกสุด: อ่าน `docs/` ก่อนเสมอ (Mandatory Docs Discovery)

ข้อมูลในไฟล์นี้เป็นเพียงมาตรฐานกลาง **ไม่ใช่ความต้องการทั้งหมดของโปรเจกต์** ก่อนวางแผน เขียนสคริปต์ ออกแบบตัวละคร หรือเขียนโค้ดใดๆ AI **ต้องอ่านไฟล์ในโฟลเดอร์ `docs/` ทั้งหมดก่อนเสมอ**:

1. [`docs/project-brief.md`](./docs/project-brief.md) — โจทย์ช่อง/โปรเจกต์, กลุ่มเป้าหมาย, สัดส่วนภาพ (กรณีต้องการสลับจากค่าเริ่มต้น), ธีมสี, ฟอนต์ และโทนการเล่าเรื่อง
2. [`docs/characters.md`](./docs/characters.md) — รายชื่อตัวละคร, รูปลักษณ์, สีเสื้อผ้า/สีผิว, ท่าทางและสีหน้าประจำตัว
3. [`docs/voice-style.md`](./docs/voice-style.md) — การตั้งค่าเสียงใน Google AI Studio (`Gemini 3.8 Flash TTS`), บุคลิกเสียงแต่ละตัวละคร และโหมดการสร้างเสียง
4. [`docs/episodes/`](./docs/episodes/) — สคริปต์และ Storyboard ของแต่ละตอน (ดูแม่แบบที่ [`docs/episodes/EP01-template.md`](./docs/episodes/EP01-template.md))

> **กฎเหล็ก (ห้ามเดา):** หากไฟล์ใดใน `docs/` ยังเป็น Template เปล่า มีช่องว่าง `[กรอกข้อมูล...]` หรือมีรายละเอียดขัดแย้งกัน **ห้ามคิดเองหรือเดาแทนผู้ใช้เด็ดขาด** ให้หยุดแล้วถามผู้ใช้ให้ชัดเจนก่อนเริ่มลงมือ

---

## 2. โครงสร้างโฟลเดอร์หลัก (Core Directory Convention)

กำหนดเฉพาะไฟล์และโฟลเดอร์หลักเพื่อให้ทุกโปรเจกต์สื่อสารตรงกันและรองรับการแก้ไขต่อใน HyperFrames Studio (ส่วนโค้ดช่วยเหลือภายใน เช่น `scripts/` ให้ AI จัดระเบียบตามความเหมาะสมของแต่ละโปรเจกต์):

```text
.
├── GEMINI.md                  # คู่มือมาตรฐานกลางฉบับนี้
├── index.html                 # Root composition ของ HyperFrames (กำหนดสเปกวิดีโอ, ตัวแปร, audio, mount ฉาก)
├── compositions/              # Sub-compositions แยก 1 ฉาก = 1 ไฟล์ (<template>)
├── docs/                      # ข้อมูลเฉพาะโปรเจกต์ (AI ต้องอ่านก่อนทำงานเสมอ)
│   ├── project-brief.md
│   ├── characters.md
│   ├── voice-style.md
│   └── episodes/
│       └── EP01-template.md
├── assets/                    # ไฟล์สื่อประกอบทั้งหมด (อ้างอิงด้วย path แบบ assets/... ห้ามมี / นำหน้า)
│   ├── audio/                 # ไฟล์เสียงพากย์จาก Google AI Studio (.wav / .mp3)
│   ├── bgm/                   # เพลงพื้นหลังปลอดลิขสิทธิ์
│   ├── sfx/                   # เสียงเอฟเฟกต์ (เช่น ป๊อป, แจ้งเตือน, ทรานซิชัน)
│   └── fonts/                 # ไฟล์ฟอนต์ภาษาไทยแบบ local (.woff2 / .ttf) — บังคับเก็บในเครื่อง
└── out/                       # ไฟล์วิดีโอ .mp4 ที่เรนเดอร์เสร็จแล้ว
```

---

## 3. สเปกวิดีโอและ Safe Zone (Video Specification)

- **สัดส่วนภาพเริ่มต้น:** แนวตั้ง **`9:16` (`1080x1920`)** สำหรับ TikTok / Instagram Reels / YouTube Shorts
- **รองรับแนวนอน:** สามารถสลับเป็น **`16:9` (`1920x1080`)** ได้ หากมีการระบุไว้ชัดเจนใน `docs/project-brief.md`
- **เฟรมเรตมาตรฐาน:** **`30 fps`**
- **การตั้งค่าใน `index.html`:** เนื่องจากค่าเริ่มต้นของ HyperFrames คือ `1920x1080` ต้องกำหนด `data-width="1080" data-height="1920" data-fps="30"` ที่ root composition เสมอ (เว้นแต่ `docs/project-brief.md` ระบุเป็น `16:9`)
- **รูปแบบไฟล์ส่งออก:** `.mp4` (H.264 + AAC) เก็บไว้ที่ `out/`

### กฎ Safe Zone สำหรับแนวตั้ง `9:16` (`1080x1920`)
เพื่อไม่ให้ตัวละคร ป้ายข้อความ หรือซับไตเติลถูกปุ่ม UI ของ TikTok / Reels / Shorts บัง ต้องยึดพื้นที่ปลอดภัยดังนี้:
- **ขอบบน:** เว้นอย่างน้อย `150px` (โซนแถบค้นหา/สถานะ)
- **ขอบล่าง:** เว้นอย่างน้อย `320px` (โซนชื่อช่อง/แคปชัน/ปุ่มเสียง — วางซับไตเติลให้อยู่เหนือระยะนี้)
- **ขอบขวา:** เว้นอย่างน้อย `140px` (โซนปุ่มไลก์/คอมเมนต์/แชร์)
- **ขอบซ้าย:** เว้นอย่างน้อย `60px`
- องค์ประกอบสำคัญ (ใบหน้าตัวละคร, ซับไตเติล, กราฟ/ตัวเลขสำคัญ) ต้องอยู่ในกรอบ Safe Zone ตลอดเวลา และ **ห้ามวาดเส้นกรอบ Safe Zone ทับลงในเฟรมวิดีโอจริง**

---

## 4. มาตรฐานงานภาพและตัวละคร (Visual & Animation Standards)

- **Video Engine:** ใช้ **`HyperFrames`** (HTML + CSS + JavaScript + GSAP + Inline SVG + FFmpeg) — Open-source (Apache 2.0) ใช้งานฟรี 100% ไม่จำกัดขนาดทีม และ Export เป็น `.mp4` ตรงๆ ผ่าน CLI (`npx hyperframes render`)
- **สไตล์ภาพเริ่มต้น:** **Flat 2D Vector + เส้นขอบเข้มหนาเท่ากัน (Uniform Dark Outline)** โทนเรียบสะอาดอ่านง่าย (แนวช่อง `ถ้าวันหนึ่ง`) สามารถปรับโทนสีและบรรยากาศได้ตาม `docs/project-brief.md`
- **ฟอนต์ภาษาไทยเริ่มต้น (Local เท่านั้น):** `Kanit` หรือ `Prompt` (หรือปรับตาม `docs/project-brief.md`) — **บังคับเก็บไฟล์ฟอนต์ (`.woff2` / `.ttf`) ไว้ใน `assets/fonts/` และโหลดผ่าน `@font-face` ด้วย relative path `assets/fonts/...`** ห้ามดึงฟอนต์ผ่าน Google Fonts CDN ระหว่างเรนเดอร์ และห้ามปล่อยให้ฟอนต์ไทยตกไปเป็นฟอนต์ระบบที่สระลอยหรืออ่านยาก

### มาตรฐานขั้นต่ำของตัวละคร (Modular SVG Puppet Rig)
ห้ามสร้างตัวละครเป็นรูปแบนชิ้นเดียวที่ขยับไม่ได้ ตัวละครทุกตัวต้องสร้างเป็น **Modular SVG Rig** แยกชิ้นส่วนพร้อมจุดหมุน (`transformOrigin` / pivot):
1. **โครงสร้างชิ้นส่วน:**
   - `head` (เอียงหัว/พยักหน้าได้)
   - `eyes` (กะพริบตาเป็นระยะ + เปลี่ยนทิศทางสายตาได้)
   - `eyebrows` (ปรับองศา/รูปทรงตามอารมณ์)
   - `mouth` (ขยับตามจังหวะเสียงพูดแบบ Lip-sync และเปลี่ยนตามอารมณ์)
   - `torso` (ลำตัว/เสื้อผ้าตาม `docs/characters.md`)
   - `leftArm` / `rightArm` (แยกต้นแขน ปลายแขน และมือ เพื่อให้ชี้ ยักไหล่ ถือของ โบกมือ หรือขยับประกอบคำพูดได้)
   - `legs` (รองรับท่ายืน/นั่ง/เดินตามบท)
2. **การเคลื่อนไหวขั้นต่ำและกฎ Deterministic Timeline:**
   - ต้องมี **idle / breathing motion** เบาๆ ตลอดเวลา ไม่ให้ตัวละครแข็งเป็นรูปนิ่ง
   - คุมการเปลี่ยนท่าทาง (pose), สีหน้า, Lip-sync และการเคลื่อนกล้องด้วย **GSAP paused timeline** ที่ลงทะเบียนใน `window.__timelines["<data-composition-id>"] = tl` เพื่อให้ seek และเรนเดอร์ได้ผลตรงกันทุกเฟรม
   - ใช้หลักการ acting ให้เป็นธรรมชาติ: แยกจังหวะชิ้นส่วนไม่ให้ขยับพร้อมกันเป็นหุ่นยนต์ (เช่น หัวเริ่มนำ แขนขยับตาม, มี anticipation / overshoot / settle) และสามารถใช้ seeded jitter (`Math.floor(t * 12)`) ได้หากต้องการอารมณ์เส้นวาดมือ
   - ปฏิบัติตามสัญญา HyperFrames: ห้ามใส่ CSS `transform` ทับกับ element ที่ GSAP กำลัง animate และห้าม tween `display`, `visibility` หรือ `autoAlpha` บน element ที่มีคลาส `.clip` โดยตรง (ให้ animate ที่ child แทน)
3. **ซับไตเติลแบบ Karaoke:**
   - แสดงเป็นกล่อง pill ขอบมน พื้นหลังกึ่งโปร่งใส อ่านชัดตัดกับฉากหลัง
   - ไฮไลต์คำทีละคำตาม word-level timestamps และตัดบรรทัดภาษาไทยให้สวยงามไม่ฉีกคำ
   - แยก track ของซับไตเติลด้วย `data-track-kind="captions"` เพื่อให้แก้ไขต่อใน HyperFrames Studio ได้สะดวก

---

## 5. มาตรฐานงานเสียง ซับวิ่ง และมิกซ์เสียง (Audio Pipeline)

### 5.1 เสียงพากย์หลัก: Google AI Studio (`Gemini 3.8 Flash TTS`)
- URL: `https://aistudio.google.com/generate-speech`
- เลือก Voice / Voice Design / Style / Expression tags (`<gasp>`, `<laugh>` ฯลฯ) ตามที่ระบุใน `docs/voice-style.md`
- **รองรับ 2 รูปแบบการทำงาน:**
  1. **ผู้ใช้ทำเสียงเอง:** ผู้ใช้เจนและดาวน์โหลดเสียงมาวางใน `assets/audio/` แล้วให้ AI นำไปทำขั้นตอนถัดไป
  2. **AI ช่วยเจนเสียงผ่าน Playwright:** เมื่อผู้ใช้สั่ง ให้เปิดด้วย **Playwright MCP** (ใช้ persistent profile `~/.local/share/playwright-mcp-profile`)
     - **กฎความปลอดภัย:** ห้ามจัดการหรือขอรหัสผ่านเด็ดขาด หากเซสชันหลุดล็อกอินให้หยุดแล้วแจ้งผู้ใช้ให้ล็อกอินในหน้าต่างเบราว์เซอร์เอง
     - เมื่อดาวน์โหลดไฟล์เสียงเก็บลง `assets/audio/` เรียบร้อย ให้ปิดเบราว์เซอร์ Playwright อย่างสะอาด
- **รองรับหลายตัวละคร/หลายคลิปต่อตอน:** สามารถใช้ไฟล์เสียงรวม 1 ไฟล์ต่อตอน หรือแยกไฟล์เสียงย่อยตามฉาก/ตัวละครก็ได้
- **ห้ามเปลี่ยนผู้ให้บริการ TTS เอง:** ห้ามให้ skill `media-use` สลับไปใช้ HeyGen TTS, ElevenLabs หรือ paid provider อื่นๆ และห้ามบังคับล็อกอิน HeyGen โดยไม่ได้รับอนุญาต

### 5.2 การถอดเวลาคำต่อคำ (Word-Level Timestamps)
- ล็อกใช้ **`faster-whisper`** (รันฟรีในเครื่อง รองรับภาษาไทยแม่นยำกว่าค่าเริ่มต้นของ `npx hyperframes transcribe` ที่เน้นภาษาอังกฤษ) เพื่อถอด word-level timestamps จากไฟล์เสียงจริงใน `assets/audio/` ออกมาเป็น JSON สำหรับคุม **ซับ Karaoke** และ **Lip-sync**
- ติดตั้งและรันภายใน Python virtual environment (`.venv`) ที่สร้างด้วย **`uv` โดยพิน Python `3.12` หรือ `3.13`** (เลี่ยงปัญหา wheel ของ `ctranslate2` บน Python `3.14` ของ Arch Linux) **ห้ามใช้ `pip install --break-system-packages`** กับ system Python

### 5.3 การคำนวณความยาวไทม์ไลน์ (Timeline & Frame Sync)
- **บังคับ:** ต้องตรวจความยาวไฟล์เสียงจริงทุกไฟล์ด้วย **`ffprobe`** ก่อนกำหนด **`data-duration`** และ **`data-start`** (หน่วยเป็นวินาที) บน root `index.html`, sub-compositions และแต่ละ `.clip` เสมอ ห้ามกะเวลาจากจำนวนตัวอักษรเอง

### 5.4 เพลงพื้นหลัง (BGM) และเสียงเอฟเฟกต์ (SFX)
- รองรับไฟล์ใน `assets/bgm/` และ `assets/sfx/`
- **กฎ `<audio>` ของ HyperFrames:** แท็ก `<audio>` ทุกตัวต้องมี `id` เสมอ (มิฉะนั้นจะไม่ถูกรวมในการมิกซ์เสียง) และห้ามเรียก `.play()` / `.pause()` ด้วย JavaScript เอง
- **Auto-ducking:** เมื่อมีเสียงพากย์ ให้ลดระดับเสียง BGM อัตโนมัติ (ประมาณ `0.12–0.18` ของระดับปกติ) และค่อยๆ เฟดขึ้นในช่วงเว้นวรรคหรือเปลี่ยนฉาก โดยใช้ attribute **`data-automation`** (volume envelope) ของ HyperFrames — ห้าม tween `volume` ด้วย GSAP ซ้ำบนแทร็กที่ใช้ `data-automation` หรือ `data-volume`
- **การคุมความดังและจังหวะ SFX:** ใช้ `npx hyperframes normalize-audio` และตรวจผลด้วย `npx hyperframes audio <file> --json` ให้ความดังรวมอยู่ราว `-16` ถึง `-14 LUFS` (true peak `<= -1 dBTP`) และวางจุด transient แรกของ SFX หลังจังหวะภาพประมาณ 1 เฟรม

---

## 6. ลำดับการทำงานและจุดตรวจบังคับ (Workflow & Checkpoints)

ทุกครั้งที่ผู้ใช้สั่งสร้างคลิปตอนใหม่ ให้ AI ดำเนินตามลำดับนี้:

1. **ตรวจเครื่องมือและอ่านบริบท (`docs/`):**
   - รัน `npx hyperframes doctor --json` เมื่อเริ่มโปรเจกต์ใหม่หรือกลับมาทำต่อ เพื่อยืนยันว่า Node.js / FFmpeg / FFprobe พร้อมใช้งาน
   - อ่าน `project-brief.md`, `characters.md`, `voice-style.md`, และสคริปต์ตอนนั้นใน `docs/episodes/` — หากมีข้อมูลขาดหรือยังเป็น Template เปล่า ให้ถามผู้ใช้ก่อน
2. **วาง Storyboard & แผนแบ่งฉาก:** แบ่งจังหวะเรื่อง, ฉากหลัง, ตัวละคร, ท่าทาง/สีหน้า, พร็อพ, จังหวะ SFX/BGM
   - 🛑 **Checkpoint 1 (บังคับ):** ส่ง Storyboard / แผนแบ่งฉากให้ผู้ใช้อนุมัติก่อนเขียนโค้ดฉากใน HyperFrames ทุกครั้ง
3. **เตรียมเสียงและถอดเวลา:** เตรียมไฟล์เสียงใน `assets/audio/` -> ตรวจความยาวจริงด้วย `ffprobe` -> รัน `faster-whisper` สร้าง word-level timestamps JSON
4. **สร้างแอนิเมชันใน HyperFrames:** สร้าง/อัปเดต `index.html` และ `compositions/*.html` (Modular SVG Character Rig, GSAP timelines, ซับ Karaoke, Lip-sync และมิกซ์ BGM/SFX ด้วย `<audio>` + `data-automation`)
5. **ตรวจสอบอัตโนมัติและภาพจริงก่อนเรนเดอร์:**
   - รัน `npx hyperframes lint` และ **`npx hyperframes check --json`** แก้ error ทั้งหมดให้ผ่าน (ตรวจ lint, runtime, layout, contrast)
   - รัน **`npx hyperframes snapshot`** (สุ่มหลายช่วงเวลาและกึ่งกลางทุกฉากด้วย `--at` / `--range` / `--composition`) แล้วเปิดดูภาพ PNG จริงเพื่อตรวจเลย์เอาต์, สระ/วรรณยุกต์ภาษาไทย, ซับ Karaoke และ Safe Zone `9:16`
   - 🛑 **Checkpoint 2 (บังคับ):** เปิดพรีวิวด้วย **`npx hyperframes preview --background`** แล้วส่งลิงก์ให้ผู้ใช้ตรวจสอบและอนุมัติก่อนเรนเดอร์ `.mp4` ฉบับเต็ม
6. **Export `.mp4`:** เรนเดอร์ไฟล์ปลายทางลงใน `out/` ด้วย **`npx hyperframes render --quality delivery -o out/<episode>.mp4`** (ใช้ `--quality draft` ระหว่างเทสต์) แล้วตรวจยืนยันความละเอียด/เฟรมเรต/ความยาวเสียง-ภาพและความดังด้วย `ffprobe` และ `npx hyperframes audio <video> --json`

---

## 7. ข้อห้ามเด็ดขาด (Anti-Goals)

- ❌ **ห้ามเสียเงินโดยไม่ขออนุญาต:** เครื่องมือทั้งหมดใน Pipeline ต้องฟรี 100% ห้ามแนะนำหรือเรียกใช้บริการ/คำสั่งที่เสียเงินหรือคลาวด์ (เช่น `npx hyperframes cloud render`, paid `media-use generate`, HeyGen paid TTS, API เสียเงินอื่นๆ) โดยไม่ได้รับอนุมัติจากผู้ใช้
- ❌ **ห้ามส่ง Usage Telemetry โดยไม่ขออนุญาต:** ข้ามการรัน `npx hyperframes events` เว้นแต่ผู้ใช้จะอนุญาตเป็นกรณีไป
- ❌ **ห้ามใช้ AI Image Generation แปะแทน Vector:** ห้ามเจนภาพ raster มาแปะเป็นฉากหรือตัวละครแทนการวาดด้วยโค้ด 2D Vector SVG (เว้นแต่ผู้ใช้สั่งเองเป็นกรณีพิเศษใน `docs/`)
- ❌ **ห้ามทำเป็นสไลด์ภาพนิ่ง:** ห้ามลดคุณภาพเป็นภาพนิ่งสลับเฟดหรือ Ken Burns เฉยๆ ตัวละครต้องมี Modular Rig ขยับแขนขา/สีหน้า/ปากได้จริง
- ❌ **ห้ามใช้เสียงหุ่นยนต์/เบสิก:** ห้ามใช้เสียงสังเคราะห์แข็งๆ แบบ Siri หรือ TTS รุ่นเก่าแทน `Gemini 3.8 Flash TTS`
- ❌ **ห้ามดึงฟอนต์หรือสื่อจากอินเทอร์เน็ตตอนเรนเดอร์:** ฟอนต์ ภาพ เสียง และสื่อทั้งหมดต้องอยู่แบบ local ใน `assets/` เท่านั้น
- ❌ **ห้ามใช้แอนิเมชันแบบ Non-Deterministic:** ห้ามใช้ `Date.now()`, `Math.random()` แบบไม่ seed, `setInterval`, `requestAnimationFrame` อิสระ หรือ `repeat: -1`
- ❌ **ห้ามเดาข้อมูลที่ว่างใน `docs/`** และ **ห้ามข้ามการตรวจความยาวเสียงด้วย `ffprobe`**

---

## 8. มาตรฐานภาษา (Language Conventions)

- **เอกสาร (`GEMINI.md`, `docs/*.md`) และการแชท:** ใช้ภาษาไทยที่กระชับ อ่านง่าย และคงศัพท์เทคนิค ชื่อไฟล์ ชื่อสัญลักษณ์ และคำสั่ง CLI เป็นภาษาอังกฤษ
- **โค้ดและไฟล์โปรเจกต์:** ชื่อไฟล์, ตัวแปร, ฟังก์ชัน, คอมเมนต์, และ Git commit messages ใช้ภาษาอังกฤษทั้งหมด
