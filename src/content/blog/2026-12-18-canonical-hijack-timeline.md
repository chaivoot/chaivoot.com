---
title: "Canonical Hijack — ไทม์ไลน์จริงที่เกิดขึ้น (กำลังอัปเดต)"
date: 2026-12-18
pillar: ai
alsoIn: ["dogs"]
format: article
excerpt: "บันทึกเวลาจริงของเคส canonical hijack กับ dogsanook.com — ตั้งแต่วันที่สังเกตอันดับหล่น ยื่น DMCA ไปถึง Google วันที่ 15 ธ.ค. 2026 (lumen 105552561) จนถึงวันที่อันดับฟื้นกลับ (จะอัปเดตเรื่อยๆ ตามจริง)"
read: 4
tags: ["SEO", "canonical hijack", "DMCA", "Lumen Database", "Google Search Console", "timeline"]
---

> 📍 **โพสต์นี้ยังอัปเดต** — จะเติมเหตุการณ์ใหม่เรื่อยๆ จนเคสจบ
>
> เป็น follow-up ของ [วันที่เว็บพนันก๊อปเว็บผมไปทั้งเว็บ](/blog/2026-12-16-canonical-hijack-dogsanook/) — ถ้ายังไม่ได้อ่าน ไปอ่านก่อนจะเข้าใจบริบทมากขึ้น

Canonical hijack ไม่ใช่เรื่องที่แก้เสร็จใน 1 วัน และจังหวะที่ **Google ตอบสนอง** คือตัวแปรที่เราควบคุมไม่ได้เลย เลยเขียนไทม์ไลน์แยกเป็นโพสต์ของตัวเอง เพื่อบันทึกเวลาจริง — อ่านง่าย + ช่วยคนที่เจอเคสคล้ายๆ กันจะได้พอประเมินได้ว่า "วันนี้อยู่ตรงไหนของกระบวนการ"

---

## Phase 1 — ตรวจพบ 🔍

### 📝 **ก่อน 15 ธ.ค. 2026** (ย้อนหลัง, วันที่แน่นอนรอเติม)

- สังเกตอันดับหน้าแรก dogsanook.com ร่วง จาก top-5 หลายคีย์เวิร์ด → หน้า 2-3-4
- Traffic ตกพร้อมกัน พิมพ์ชื่อแบรนด์ยังไม่เจอหน้าแรก
- เปิด Google Search Console → URL Inspection
- เจอข้อความ **"Duplicate, Google chose different canonical than user"**
- Google-selected canonical: `tq88thai.net`
- ไปส่อง `tq88thai.net` — เห็นว่าก๊อป dogsanook ทั้งเว็บ
- RDAP lookup → nameservers `BET8/BET9.baodao-tw.com` (เครือเว็บเดิมพัน)

*(คุณช่วยเติมวันที่แน่นอนของแต่ละสเต็ปด้านบนตรงนี้ได้)*

---

## Phase 2 — ลงมือ 🎯

### ✅ **15 ธ.ค. 2026 — ยื่น DMCA ไปที่ Google**

Submit คำร้องผ่าน Google DMCA form:

- **Sender:** Chaivoot Patipakorn (TH)
- **Recipient:** Google LLC, Mountain View, CA
- **Original URLs:** dogsanook.com — 5 URLs
- **Allegedly infringing URLs:** tq88thai.net — 4 URLs
- **Jurisdiction:** TH

เนื้อหาในคำร้อง ระบุว่า dogsanook.com เป็นเว็บทางการของกิจการครูฝึกสุนัขถึงบ้าน "หมาสนุก" ในกรุงเทพฯ และตัวก๊อปได้ลอกเว็บมาทั้งหมด — รวมถึง text, images, layout, แม้แต่เครดิต "Developed by Fundamental" ก็ยังติดมา เปลี่ยนแค่บรรทัดลิขสิทธิ์ท้ายเว็บ

Google ประกาศคำร้องนี้ลง **Lumen Database** เป็น public notice เรียบร้อย — notice ID: **105552561**

🔗 ดูได้ที่: lumendatabase.org/notices/105552561

### ✅ **15 ธ.ค. 2026 — Request Indexing หน้าแรก**

ใน GSC → URL Inspection → "Request Indexing" กด re-crawl หน้าจริงเพื่อให้ Google กลับมาเก็บใหม่

### 📝 **15-16 ธ.ค. 2026 — แจ้ง spam report เสริม** *(รอเติม status)*

แจ้งเพิ่มเรื่อง cloaking behavior ของ tq88thai.net ที่เสิร์ฟคนละเวอร์ชันระหว่าง human visitor กับ bot

---

## Phase 3 — ติดตั้งเกราะเสริม 🛡️

### ✅ **16 ธ.ค. 2026 — เขียน war-story post**

[วันที่เว็บพนันก๊อปเว็บผมไปทั้งเว็บ — แล้ว Google เลือกตัวปลอมเป็นตัวจริง](/blog/2026-12-16-canonical-hijack-dogsanook/) — บันทึกทั้งอาการ, วิธีสืบ, วิธีแก้ ไว้ให้คนอื่นอ่านด้วย

### ✅ **16 ธ.ค. 2026 — ขึ้น self-defending canonical JS**

ใส่สคริปต์ตรวจ hostname บน chaivoot.com — ถ้าหน้านี้ถูกเสิร์ฟจากโดเมนที่ไม่ใช่ของเรา redirect กลับทันที (เกราะชั้นที่สองกันคนจริงหลงเข้าตัวก๊อป ไม่ช่วย bot indexing แต่ก็ไม่เสียหายที่มี)

---

## Phase 4 — รอผล ⏳

### ⏳ **รอ Google ตอบรับ DMCA** *(วันที่: รอ)*

ปกติ Google จะส่ง email แจ้งเตือนเมื่อพิจารณาคำร้องเสร็จ — อาจเป็นหลายวันถึงหลายสัปดาห์

### ⏳ **รอ tq88thai.net ถูกถอดออกจาก Google Search** *(วันที่: รอ)*

หลัง DMCA ผ่าน — Google จะถอดหน้าที่ละเมิดออกจากผลค้นหา

### ⏳ **รอ Google-selected canonical เด้งกลับ dogsanook.com** *(วันที่: รอ)*

หลังตัวก๊อปหาย Google ต้องมา re-evaluate ว่าหน้าไหนคือ canonical ที่ถูกต้อง — ปกติใช้เวลาอีกไม่กี่วัน

### ⏳ **รอหน้าแรก dogsanook.com กลับเข้า index** *(วันที่: รอ)*

ตอน URL Inspection ควรเห็นว่า "URL is on Google" อีกครั้ง

### ⏳ **รออันดับฟื้นกลับระดับก่อนโดน** *(วันที่: รอ)*

อาจจะไม่ 100% ของเดิมทันที แต่ควรจะค่อยๆ ขยับขึ้นหลังจาก canonical signal กลับเป็นปกติ

---

## บทเรียนระหว่างทาง (จะเติมเรื่อยๆ)

### 📌 ส่งคำร้อง DMCA = เป็น public record

ตอนยื่น DMCA ไป Google ไม่ได้บอกเราล่วงหน้าว่าจะส่งคำร้องของเราไปลง [Lumen Database](https://lumendatabase.org/) ซึ่งเป็น **public archive** ของ takedown notices ทั่วโลก ค้นหาได้

ชื่อเราในฐานะ sender จะปรากฏบน public page — ผมเช็กดูแล้วส่วน "ที่อยู่" เขาเขียน `[Private]` ให้ แต่ชื่อ-นามสกุลเปิดเผย

**ไม่ใช่เรื่องผิดครับ** แต่คนที่คิดจะยื่น DMCA ควรรู้ไว้ว่าชื่อคุณจะอยู่ใน public record นี้ไปตลอด (ค้นด้วย Lumen search ได้)

### 📌 เร็วที่สุดที่ทำได้ = ยิ่งจบเร็ว

ตั้งแต่สังเกตอันดับหล่น → ยื่น DMCA → ใช้เวลาไม่นาน (ไม่กี่วัน) เพราะหลักฐานพร้อมและ Google DMCA form กรอกไม่ซับซ้อน — ยิ่งยื่นเร็ว ยิ่งให้ Google มีเวลา re-evaluate เร็ว

(เติมบทเรียนอื่นๆ ที่ค้นพบระหว่างทางตรงนี้ได้)

---

## ปิดท้ายชั่วคราว

โพสต์นี้จะอัปเดตเรื่อยๆ จนกว่าเคสจะปิด ถ้าใครเจอเคสคล้ายๆ กัน อยากแลกเปลี่ยนประสบการณ์ ทักทาง LINE ได้ครับ

<p><a class="btn btn-line" href="https://line.me/ti/p/zcsfWQiMW4" target="_blank" rel="noopener">แลกเปลี่ยนประสบการณ์ทาง LINE →</a><br><small style="color:var(--fg-muted)">ไม่ใช่สคริปต์ขายอะไร / แค่คุยกันคนทำเว็บ</small></p>
