# Pro Skills Suite — คู่มือชุด Skill ทั้งหมด (30 ตัว)

ชุด skill สำหรับยกระดับคุณภาพงานของ Claude (ทุกรุ่น รวมถึง Opus 4.8 และโมเดล local เช่น Qwen ใน pipeline) โดย encode วินัยการทำงาน, decision frameworks, defaults ที่เลือกมาแล้ว และ pitfalls ที่เจอบ่อย — ปรับให้เข้ากับบริบทธุรกิจไทย

> **หลักการสำคัญ:** skill ไม่ได้ "ฉีดความฉลาด" ให้โมเดล แต่ทำให้โมเดลตัดสินใจและทำงานแบบมืออาชีพที่มีประสบการณ์ ซึ่งในทางปฏิบัติคือตัวแยกระหว่างผลงานธรรมดากับผลงานคุณภาพสูง

---

## สถาปัตยกรรม: 4 ชั้น

### 🧭 Layer 0 — Router (1 ตัว)
| Skill | หน้าที่ |
|---|---|
| `pro-skill-router` | แผนที่ + สูตรผสม + กฎตัดสินสำหรับเลือก skill ให้ถูกและน้อยที่สุด — ปรึกษาตัวนี้ก่อนโหลดตัวอื่น |

### 🧠 Layer 1 — Meta: บริหารตัวเองระหว่างทำงาน (3 ตัว)
| Skill | หน้าที่ | ใช้เมื่อ |
|---|---|---|
| `hard-task-execution` | decompose → act → verify → decide สำหรับงาน multi-step | งานซับซ้อน ใช้ tools ต่อเนื่อง แผนอาจแก้กลางทาง |
| `pro-context-economy` | เข้าใจ context ครบก่อนทำ + output ไม่มีคำสิ้นเปลือง | งานที่โทเคนเป็นต้นทุน / agent pipeline / ต้องแม่นยำ |
| `pro-work-quality` | วินัยพื้นฐานงานทั่วไปแบบเบา | งานชิ้นเดียวธรรมดา — **ห้ามโหลดคู่กับ hard-task-execution** |

### 💼 Layer 2 — Process/Domain: งานอาชีพแต่ละแบบ (10 ตัว)
| Skill | หน้าที่ |
|---|---|
| `pro-coding-workflow` | เขียน/แก้/รีวิวโค้ด, วินัย debug (reproduce → trace → falsify) |
| `pro-document-crafting` | เอกสารธุรกิจ, proposal, SOW + ธรรมเนียมเอกสารไทย (VAT/หัก ณ ที่จ่าย, พ.ศ., TH Sarabun) |
| `pro-analysis-planning` | เปรียบเทียบ, ประมาณการ, ตัดสินใจ, pre-mortem, skeptical review |
| `pro-business-advisor` | กลยุทธ์, pricing, unit economics — run the numbers ก่อนแนะนำเสมอ |
| `pro-creative-writer` | งานเขียนเชิงเล่าเรื่อง, brand storytelling, จังหวะภาษาไทย |
| `pro-seo-consultant` | intent ก่อน keyword, long-tail สำหรับ SME, SEO ภาษาไทย, local SEO |
| `pro-marketing-planner` | แคมเปญ, ช่องทางไทย (LINE OA/FB/TikTok), funnel, kill criteria |
| `pro-legal-advisor` | รีวิวสัญญา 🔴🟡⚪, PDPA, licensing — legal information ไม่ใช่ legal advice |
| `pro-customer-comms` | ตอบลูกค้า, แจ้งข่าวร้าย, รับมือลูกค้าโกรธ, ระดับภาษาไทย |
| `pro-sales-outreach` | cold outreach, discovery, objection handling, วินัย follow-up |

### ⚙️ Layer 3 — Technical: การตัดสินใจเชิงเทคนิค (10 ตัว)
| Skill | หน้าที่ |
|---|---|
| `pro-system-architecture` | ออกแบบระบบ, service boundaries, API, ลำดับการ scale จากถูกไปแพง |
| `pro-database-multitenancy` | schema, index, เลือก tenancy model, zero-downtime migration |
| `pro-auth-design` | login, JWT/session, OAuth/SSO (LINE Login, Azure AD), RBAC per-tenant |
| `pro-saas-billing` | plans/entitlements, subscription lifecycle, PromptPay, ภาษีไทย |
| `pro-docker-cicd` | Dockerfile production, GitLab CI/GitHub Actions, pipeline debugging |
| `pro-cloud-deployment` | เลือก platform (รวม on-prem GPU), zero-downtime deploy, backup 3-2-1 |
| `pro-ai-agent-architecture` | agent loops, multi-agent DAG, human gates, model routing, evals |
| `pro-event-driven-queue` | queue/broker, idempotency, outbox pattern, DLQ |
| `pro-monitoring-observability` | structured logs, correlation ID, alerting แบบ symptom-based |
| `pro-security-performance` | OWASP shortlist (เน้น IDOR), profile-ก่อน-optimize, caching |

---

## วิธีติดตั้ง

### claude.ai (web/app)
1. Settings → Capabilities → Skills → Upload
2. อัปโหลดไฟล์ `.skill` ทีละตัว (หรือกด Save skill จากไฟล์ที่แชร์ในแชท)
3. โมเดลจะเลือกใช้เองจาก description เมื่องานเข้าเงื่อนไข

### Claude Code
1. แตกไฟล์ `.skill` (เป็น zip ธรรมดา) ไปวางที่ `.claude/skills/<ชื่อ-skill>/SKILL.md` (ระดับโปรเจกต์) หรือ `~/.claude/skills/` (ระดับเครื่อง)
2. **แนะนำเพิ่ม:** ก๊อป catalog + recipe table จาก `pro-skill-router` ไปวางใน `CLAUDE.md` ด้วย — เป็นที่เดียวที่การันตีว่าแผนที่อยู่ใน context ตั้งแต่ต้น

### Agent pipeline (SDLC Office / LangGraph)
**อย่าให้ agent เลือกเองจาก 24 ตัว** — assign แบบ fix ใน config ต่อ role:

| Agent | Skills |
|---|---|
| PO / Analyst | analysis-planning, document-crafting |
| SA / Architect | system-architecture, database-multitenancy, auth-design |
| DEV | coding-workflow, context-economy (+ technical skill ตาม work order) |
| QA | coding-workflow, security-performance |
| DevOps | docker-cicd, cloud-deployment, monitoring-observability |
| ทุก agent ที่รันยาว | + hard-task-execution |
| ตอนออกแบบ orchestrator เอง | ai-agent-architecture |

วิธี inject: อ่านเนื้อ SKILL.md ต่อท้าย system prompt ของ agent นั้นๆ หรือใช้กลไก skill loading ของ framework ที่ใช้

---

## กฎการใช้งาน (สรุปจาก pro-skill-router)

1. **งาน trivial → โหลดศูนย์ตัว** ตอบเลย
2. **Budget: 1 meta + 1-2 domain, เพดาน 4 ตัวต่องาน** — ต้องการตัวที่ 5 = งานควรแตกเป็นเฟส แล้วโหลดต่อเฟส
3. **โหลดตัวที่เป็นเจ้าของ "การตัดสินใจตอนนี้"** ไม่ใช่ทุกชั้นที่ระบบแตะ — แต่ละ skill มี cross-reference ชี้ตัวถัดไปเมื่อถึงขั้นตอนนั้น
4. **คู่ที่ห้ามชน:** work-quality ⛔ hard-task-execution / ดีลรายตัว → sales, แคมเปญ → marketing, ลูกค้าเดิม → customer-comms
5. Skill ที่ trigger ผิดบ่อย → แก้ที่ description ไม่ใช่เนื้อหา

---

## ที่มาของชุดนี้ (สรุปบทสนทนา)

1. เริ่มจากคำถาม: ถ่ายทอดความสามารถ Claude Fable 5 → Opus 4.8 ผ่าน SKILL.md ได้ไหม — คำตอบ: ถ่ายทอด "ความฉลาด" ไม่ได้ แต่ถ่ายทอด "วินัยการทำงาน" ได้และให้ผลจริง
2. สร้าง 4 skills แรก (coding, document, analysis, work-quality)
3. คุณนำ `hard-task-execution` มาให้วิเคราะห์ — เป็น metacognitive skill คุณภาพสูง ตัดสินใจ**แยกไว้เป็น Layer 1** ไม่ merge และปรับ 2 ตัวเดิมให้ไม่ทับซ้อน (work-quality กลายเป็น lightweight, coding-workflow อ้างถึงมันตอนงานใหญ่)
4. เพิ่ม 7 business/professional skills (business, creative, SEO, marketing, legal, customer comms, sales)
5. เพิ่ม `pro-context-economy` — แม่นยำ + ประหยัดโทเคน โดยหลักคือ อ่านแบบ targeted และตัดความสิ้นเปลืองที่ output ไม่ใช่ตัดความถูกต้อง
6. เพิ่ม 10 technical skills ตาม grouping ที่คุณกำหนด
7. ปิดท้ายด้วย `pro-skill-router` — เพราะที่ 23+ ตัว ความเสี่ยงหลักคือเลือกผิด/โหลดเกิน ไม่ใช่ความรู้ไม่พอ

---

## บำรุงรักษาชุด

- เจอ skill trigger ผิดหรือไม่ trigger → ปรับ description ให้ pushy ขึ้นหรือแคบลง (description คือกลไก trigger หลัก)
- เนื้อหาเทคนิคมีวันหมดอายุ (ราคา cloud, ชื่อบริการ, กฎภาษี) → รีวิวทุก 6-12 เดือน
- ทุกไฟล์เป็น Markdown แก้ได้เอง; แก้แล้ว zip ใหม่หรือใช้ package script เดิม
- ไฟล์ .skill = zip ที่มี SKILL.md อยู่ข้างใน เปิดดู/แก้ได้ทุกเมื่อ

### 🎬 Layer 4 — Media: Video/Audio Production (6 ตัว — เพิ่มภายหลัง)
| Skill | หน้าที่ |
|---|---|
| `pro-video-editing` | EDL-first editing, ffmpeg, B-roll (รวม context-aware), beat-sync, asset management |
| `pro-audio-post` | cleanup (noise/hum/echo/wind/click), voice chain, ตัด dead air/เอ่อ/หายใจ, ducking, loudness |
| `pro-subtitle-captioning` | Whisper/whisperX, timing rules ภาษาไทย, karaoke/word-highlight (ASS), แปลหลายภาษา |
| `pro-color-motion` | correction→grading, WB/exposure/LUT, lower thirds, motion principles, Thai text rendering |
| `pro-video-storytelling` | Hook/Build-up/Climax/CTA, retention pacing, script NLP, repurposing ยาว→สั้น |
| `pro-media-ai-pipeline` | detection stack (scene/face/speaker/silence/emotion/highlight/object/OCR), speech AI, สถาปัตยกรรม AI editor |

**Agent pipeline เพิ่มเติม:** Video-editor agent → video-editing + audio-post + subtitle-captioning / Creative agent → video-storytelling + creative-writer / AI-editor product team → media-ai-pipeline + ai-agent-architecture
