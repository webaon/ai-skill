# Pro Skills Suite — คู่มือชุด Skill ทั้งหมด (37 ตัว)

ชุด skill สำหรับยกระดับคุณภาพงานของ Claude (ทุกรุ่น รวมถึง Opus 4.8, Fable 5 และโมเดล local เช่น Qwen ใน pipeline) โดย encode วินัยการทำงาน, decision frameworks, defaults ที่เลือกมาแล้ว และ pitfalls ที่เจอบ่อย — ปรับให้เข้ากับบริบทธุรกิจไทย

> **หลักการสำคัญ:** skill ไม่ได้ "ฉีดความฉลาด" ให้โมเดล แต่ทำให้โมเดลตัดสินใจและทำงานแบบมืออาชีพที่มีประสบการณ์ ซึ่งในทางปฏิบัติคือตัวแยกระหว่างผลงานธรรมดากับผลงานคุณภาพสูง

---

## สถาปัตยกรรม: 7 ชั้น

### 🧭 Layer 0 — Router (1 ตัว)
| Skill | หน้าที่ | ใช้เมื่อ |
|---|---|---|
| `pro-skill-router` | แผนที่ + สูตรผสม + กฎตัดสินสำหรับเลือก skill ให้ถูกและน้อยที่สุด | ก่อนเริ่มงานที่ไม่ trivial ทุกครั้ง, งานคาบเกี่ยวหลาย domain, ไม่แน่ใจว่าจะโหลดตัวไหน, หรือ 2 skill ดูซ้อนกัน |

### 🧠 Layer 1 — Meta: บริหารตัวเองระหว่างทำงาน (3 ตัว)
| Skill | หน้าที่ | ใช้เมื่อ |
|---|---|---|
| `hard-task-execution` | decompose → act → verify → decide สำหรับงาน multi-step | งานซับซ้อน ใช้ tools ต่อเนื่อง แผนอาจแก้กลางทาง มี deliverable จริง |
| `pro-context-economy` | เข้าใจ context ครบก่อนทำ + output ไม่มีคำสิ้นเปลือง | งานที่โทเคนเป็นต้นทุน / agent pipeline / ต้องแม่นยำสูง |
| `pro-work-quality` | วินัยพื้นฐานงานทั่วไปแบบเบา | งานชิ้นเดียวธรรมดา (ตอบคำถาม, สรุป, แปล) — **ห้ามโหลดคู่กับ hard-task-execution** |

### 💼 Layer 2 — Process/Domain: งานอาชีพแต่ละแบบ (10 ตัว)
| Skill | หน้าที่ | ใช้เมื่อ |
|---|---|---|
| `pro-coding-workflow` | เขียน/แก้/รีวิวโค้ด, วินัย debug (reproduce → trace → falsify) | งาน dev ทุกชนิด แม้ "แค่ script เล็กๆ" |
| `pro-document-crafting` | เอกสารธุรกิจ, proposal, SOW + ธรรมเนียมเอกสารไทย (VAT/หัก ณ ที่จ่าย, พ.ศ., TH Sarabun) | ต้องร่าง/ปรับเอกสารที่ส่งลูกค้าหรือผู้บริหาร |
| `pro-analysis-planning` | เปรียบเทียบ, ประมาณการ, ตัดสินใจ, pre-mortem, skeptical review | "ควรทำ A หรือ B", ประเมิน timeline/งบ, วางแผนโปรเจกต์ |
| `pro-business-advisor` | กลยุทธ์, pricing, unit economics — run the numbers ก่อนแนะนำเสมอ | คำถามเชิงธุรกิจ, ตั้งราคา, ประเมินโอกาส/โมเดลธุรกิจ |
| `pro-creative-writer` | งานเขียนเชิงเล่าเรื่อง, brand storytelling, จังหวะภาษาไทย | ต้องการงานเขียนที่ "โดนใจ" ไม่ใช่แค่ให้ข้อมูล |
| `pro-seo-consultant` | intent ก่อน keyword, long-tail สำหรับ SME, SEO ภาษาไทย, local SEO | เขียนบทความ SEO, ทำไม traffic ตก, วางโครงสร้างเว็บเพื่ออันดับ |
| `pro-marketing-planner` | แคมเปญ, ช่องทางไทย (LINE OA/FB/TikTok), funnel, kill criteria | วางแผนโปรโมท/แคมเปญ/ปฏิทินคอนเทนต์ |
| `pro-legal-advisor` | รีวิวสัญญา 🔴🟡⚪, PDPA, licensing — legal information ไม่ใช่ legal advice | มีสัญญา/ข้อตกลง/NDA/license ให้ตรวจก่อนเซ็น |
| `pro-customer-comms` | ตอบลูกค้า, แจ้งข่าวร้าย, รับมือลูกค้าโกรธ, ระดับภาษาไทย | ต้องตอบลูกค้าเดิม (แม้แค่ข้อความเดียว) |
| `pro-sales-outreach` | cold outreach, discovery, objection handling, วินัย follow-up | ต้องปิดดีลใหม่, ตาม follow-up, ตอบ "แพงไป/ขอคิดดูก่อน" |

### ⚙️ Layer 3 — Technical: การตัดสินใจเชิงเทคนิค (10 ตัว)
| Skill | หน้าที่ | ใช้เมื่อ |
|---|---|---|
| `pro-system-architecture` | ออกแบบระบบ, service boundaries, API, ลำดับการ scale จากถูกไปแพง | ออกแบบระบบใหม่, รีวิว architecture เดิม |
| `pro-database-multitenancy` | schema, index, เลือก tenancy model, zero-downtime migration | ออกแบบตาราง/schema, ทำ SaaS หลายลูกค้า, วางแผน migration |
| `pro-auth-design` | login, JWT/session, OAuth/SSO (LINE Login, Azure AD), RBAC per-tenant | ทำระบบ login/สิทธิ์การเข้าถึง, ต่อ social/enterprise login |
| `pro-saas-billing` | plans/entitlements, subscription lifecycle, PromptPay, ภาษีไทย | ทำระบบเก็บเงินรายเดือน/subscription/free trial |
| `pro-docker-cicd` | Dockerfile production, GitLab CI/GitHub Actions, pipeline debugging | เขียน/แก้ Dockerfile, ทำ/ไล่บั๊ก CI/CD pipeline |
| `pro-cloud-deployment` | เลือก platform (รวม on-prem GPU), zero-downtime deploy, backup 3-2-1 | จะ deploy ขึ้น production, เลือก cloud/server, วาง backup |
| `pro-ai-agent-architecture` | agent loops, multi-agent DAG, human gates, model routing, evals | ออกแบบ/ดีบัก agent, chatbot ที่ใช้ tools, RAG, multi-agent pipeline |
| `pro-event-driven-queue` | queue/broker, idempotency, outbox pattern, DLQ | งานควรแยกไป background job/queue, message หาย/ซ้ำ |
| `pro-monitoring-observability` | structured logs, correlation ID, alerting แบบ symptom-based | ตั้ง monitoring/alert, "ระบบล่มไม่รู้ตัว/ช้าไม่รู้สาเหตุ" |
| `pro-security-performance` | OWASP shortlist (เน้น IDOR), profile-ก่อน-optimize, caching | ตรวจช่องโหว่, รับมือเหตุการณ์ความปลอดภัย, endpoint ช้า |

### 🎬 Layer 4 — Media: Video/Audio Production (6 ตัว)
| Skill | หน้าที่ | ใช้เมื่อ |
|---|---|---|
| `pro-video-editing` | EDL-first editing, ffmpeg, B-roll (รวม context-aware), beat-sync, asset management | ตัด/รวม/resize วิดีโอ, ใส่ B-roll, เตรียมไฟล์ลง TikTok/Reels/YouTube |
| `pro-audio-post` | cleanup (noise/hum/echo/wind/click), voice chain, ตัด dead air/เอ่อ/หายใจ, ducking, loudness | เสียงพากย์/อัดไม่ดี, ต้อง balance เพลงกับเสียงพูด |
| `pro-subtitle-captioning` | Whisper/whisperX, timing rules ภาษาไทย, karaoke/word-highlight (ASS), แปลหลายภาษา | ทำซับ/แคปชั่น, transcribe พร้อม timestamp, แปลซับ |
| `pro-color-motion` | correction→grading, WB/exposure/LUT, lower thirds, motion principles, Thai text rendering | ภาพเหลือง/มืด/ซีด, ใส่ look/LUT, ทำ title/lower-third/animation |
| `pro-video-storytelling` | Hook/Build-up/Climax/CTA, retention pacing, script NLP, repurposing ยาว→สั้น | วางโครงสร้าง/เขียนสคริปต์วิดีโอ, ทำไมคนดูหลุดกลางคลิป |
| `pro-media-ai-pipeline` | detection stack (scene/face/speaker/silence/emotion/highlight/object/OCR), speech AI, สถาปัตยกรรม AI editor | สร้างฟีเจอร์ตัดคลิปอัตโนมัติ/auto-highlight/auto-reframe |

### 🧩 Layer 5 — Psychology & Persuasion: ทำไมคนตัดสินใจแบบนั้น (6 ตัว)
| Skill | หน้าที่ | ใช้เมื่อ |
|---|---|---|
| `cognitive-biases` | จับ bias ในการตัดสินใจ/แผน/estimate แล้วแย้งแบบ devil's-advocate | รีวิวแผน/ข้อเสนอหา blind spot, ประเมิน timeline/งบ, สงสัยว่าตัดสินใจถูกไหม |
| `nudge-theory` | ออกแบบ choice architecture — default, ลำดับตัวเลือก, opt-in/opt-out — โดยไม่ลิดรอนสิทธิ์เลือก | ออกแบบฟอร์ม, หน้าเลือกแพ็กเกจ, ตั้งค่า default, อยากให้คนเลือกตัวเลือกหนึ่งเป็นพิเศษ |
| `behavioral-design` | ออกแบบฟีเจอร์/ผลิตภัณฑ์ให้เกิดพฤติกรรม (Fogg, Hooked, EAST, habit loop) | user ไม่กลับมาใช้, onboarding คนหลุด, อยากเพิ่ม retention/engagement |
| `behavioral-finance` | จิตวิทยาเงิน — กลัวขาดทุน, present bias, พฤติกรรมการออม/ลงทุน/ซื้อประกัน | ลูกค้าลังเลเรื่องเงิน, วางแผนการเงิน, ออกแบบ feature กระตุ้นให้คนออม/ลงทุน |
| `sales-psychology` | ศาสตร์การโน้มน้าวใจในสถานการณ์ขายจริง (ไม่ใช่แค่สคริปต์) | เข้าใจกลไกว่าทำไมลูกค้าไม่ซื้อ/ดีลติดขัดแม้ตามสคริปต์แล้ว |
| `ai-human-behavior` | จิตวิทยา human-AI interaction — ความเชื่อใจ, การยอมรับ, UX ของ AI | ออกแบบ chatbot/agent, user ไม่เชื่อ AI, พนักงานไม่ยอมใช้ AI, กลัว AI แย่งงาน |

### 🏢 Layer 6 — Vertical Playbook: จำลองทีมงานเฉพาะธุรกิจ (1 ตัว)
| Skill | หน้าที่ | ใช้เมื่อ |
|---|---|---|
| `ai-consulting-firm` | จำลองทีมที่ปรึกษาประกัน/การเงิน/ขาย/เทคโนโลยี/คอนเทนต์ครบวงจร (5 role: Chief Financial Planner, Chief Insurance Strategist, Sales Strategy Architect, Business & AI Systems Architect, Content & Education Advisor) เจาะตลาดไทย | ทำงานให้ธุรกิจประกัน/การเงินไทยโดยตรง หรือมีคนเรียก role ข้างต้นตรงๆ — โหลดตัวนี้ตัวเดียวพอ ไม่ต้องประกอบ skill ทั่วไปเอง |

---

## เลือก skill ยังไงเมื่อดูซ้อนกัน (กันความสับสนที่พบบ่อย)

หลาย skill ในชุดนี้ "ฟังดูใกล้กัน" แต่ตอบคนละคำถาม ยึดหลักนี้:

| ถ้าโจทย์คือ... | ใช้ตัวนี้ | ไม่ใช่ตัวนี้ |
|---|---|---|
| กำลังจะรีวิว/แย้งแผนหรือการตัดสินใจที่มีอยู่แล้ว | `cognitive-biases` | `pro-analysis-planning` (นั่นคือตัวสร้างแผน ไม่ใช่ตัวแย้ง) |
| ต้องคุยตามงาน/ปิดดีลจริง | `pro-sales-outreach` | `sales-psychology` (เสริมเมื่อดีลติดขัดจริงๆ เท่านั้น) |
| ลูกค้ากลัวขาดทุน/ลังเลเรื่องเงิน | `behavioral-finance` | `pro-business-advisor` (นั่นคือเลขของเรา ไม่ใช่จิตวิทยาลูกค้า) |
| user ไม่กลับมาใช้ฟีเจอร์/แอป | `behavioral-design` | `pro-marketing-planner` (นั่นคือการหาลูกค้าใหม่ ไม่ใช่พฤติกรรมในระบบ) |
| ออกแบบ default/ลำดับตัวเลือกในฟอร์มหรือหน้าราคา | `nudge-theory` | `pro-document-crafting` (นั่นคือจัดรูปแบบเอกสาร ไม่ใช่ตัดสินใจเรื่อง default) |
| chatbot/agent ที่ user ไม่เชื่อหรือไม่ยอมใช้ | `ai-human-behavior` | `pro-ai-agent-architecture` (นั่นคือกลไกเบื้องหลัง ไม่ใช่ความเชื่อใจของ user) — งานใหญ่มักต้องใช้คู่กัน |
| งานประกัน/การเงินไทยที่มีหลายมิติในตัวเดียว | `ai-consulting-firm` | ประกอบ business-advisor + sales-outreach + document-crafting + behavioral-finance เอง (ซ้ำซ้อนและเปลืองงบ token) |

รายละเอียดกฎตัดสินแบบเต็ม + สูตรผสมทุก task shape อยู่ใน `pro-skill-router` (Layer 0) — โหลดตัวนั้นก่อนเสมอเมื่อไม่แน่ใจ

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
**อย่าให้ agent เลือกเองจาก 37 ตัว** — assign แบบ fix ใน config ต่อ role:

| Agent | Skills |
|---|---|
| PO / Analyst | analysis-planning, document-crafting |
| SA / Architect | system-architecture, database-multitenancy, auth-design |
| DEV | coding-workflow, context-economy (+ technical skill ตาม work order) |
| QA | coding-workflow, security-performance |
| DevOps | docker-cicd, cloud-deployment, monitoring-observability |
| Sales / CRM | sales-outreach (+ sales-psychology เฉพาะดีลที่ติดขัดจริง) |
| Growth / Product | behavioral-design, nudge-theory |
| ทุก agent ที่รันยาว | + hard-task-execution |
| ตอนออกแบบ orchestrator เอง | ai-agent-architecture (+ ai-human-behavior ถ้าเจอ end user) |
| ที่ปรึกษาประกัน/การเงินไทย | ai-consulting-firm อย่างเดียว |

วิธี inject: อ่านเนื้อ SKILL.md ต่อท้าย system prompt ของ agent นั้นๆ หรือใช้กลไก skill loading ของ framework ที่ใช้

---

## กฎการใช้งาน (สรุปจาก pro-skill-router)

1. **งาน trivial → โหลดศูนย์ตัว** ตอบเลย
2. **Budget: 1 meta + 1-2 domain, เพดาน 4 ตัวต่องาน** — ต้องการตัวที่ 5 = งานควรแตกเป็นเฟส แล้วโหลดต่อเฟส (ยกเว้น `ai-consulting-firm` ที่นับเป็น 1 การโหลดจบในตัว ไม่ต้องพ่วงตัวอื่น)
3. **โหลดตัวที่เป็นเจ้าของ "การตัดสินใจตอนนี้"** ไม่ใช่ทุกชั้นที่ระบบแตะ — แต่ละ skill มี cross-reference ชี้ตัวถัดไปเมื่อถึงขั้นตอนนั้น
4. **คู่ที่ห้ามชน:** work-quality ⛔ hard-task-execution / ดีลรายตัว → sales, แคมเปญ → marketing, ลูกค้าเดิม → customer-comms
5. **คู่ที่มักสับสน (ดูตารางด้านบน):** cognitive-biases ↔ analysis-planning, sales-psychology ↔ sales-outreach, behavioral-finance ↔ business-advisor, behavioral-design ↔ marketing-planner, nudge-theory ↔ document-crafting, ai-human-behavior ↔ ai-agent-architecture
6. Skill ที่ trigger ผิดบ่อย → แก้ที่ description ไม่ใช่เนื้อหา

---

## ที่มาของชุดนี้ (สรุปบทสนทนา)

1. เริ่มจากคำถาม: ถ่ายทอดความสามารถ Claude Fable 5 → Opus 4.8 ผ่าน SKILL.md ได้ไหม — คำตอบ: ถ่ายทอด "ความฉลาด" ไม่ได้ แต่ถ่ายทอด "วินัยการทำงาน" ได้และให้ผลจริง
2. สร้าง 4 skills แรก (coding, document, analysis, work-quality)
3. คุณนำ `hard-task-execution` มาให้วิเคราะห์ — เป็น metacognitive skill คุณภาพสูง ตัดสินใจ**แยกไว้เป็น Layer 1** ไม่ merge และปรับ 2 ตัวเดิมให้ไม่ทับซ้อน (work-quality กลายเป็น lightweight, coding-workflow อ้างถึงมันตอนงานใหญ่)
4. เพิ่ม 7 business/professional skills (business, creative, SEO, marketing, legal, customer comms, sales)
5. เพิ่ม `pro-context-economy` — แม่นยำ + ประหยัดโทเคน โดยหลักคือ อ่านแบบ targeted และตัดความสิ้นเปลืองที่ output ไม่ใช่ตัดความถูกต้อง
6. เพิ่ม 10 technical skills ตาม grouping ที่คุณกำหนด
7. เพิ่ม `pro-skill-router` — เพราะที่ 23+ ตัว ความเสี่ยงหลักคือเลือกผิด/โหลดเกิน ไม่ใช่ความรู้ไม่พอ
8. เพิ่ม 6 media skills (video/audio production)
9. พบว่าไฟล์ .skill ชุดเดียวกันถูกก๊อปกระจายอยู่หลายโฟลเดอร์ (business/, Sass/, context/, ไฟล์หลวมใน VDO/ และ root, backup เก่าใน files-skill-วิธีใช้งาน/) — รวมเป็นแหล่งเดียวที่ `pro-skills-suite/` แล้วลบสำเนาซ้ำทั้งหมด
10. เพิ่ม **Layer 5 — จิตวิทยา/การโน้มน้าวใจ** (6 skills จากโฟลเดอร์ Sales Psychology เดิม) และ **Layer 6 — Vertical Playbook** (`ai-consulting-firm`) เข้าชุด พร้อมอัปเดต router ให้ครอบคลุมทั้ง 37 skill และเพิ่มกฎแยกความสับสนระหว่าง skill ที่ดูซ้อนกัน

---

## บำรุงรักษาชุด

- เจอ skill trigger ผิดหรือไม่ trigger → ปรับ description ให้ pushy ขึ้นหรือแคบลง (description คือกลไก trigger หลัก)
- เนื้อหาเทคนิคมีวันหมดอายุ (ราคา cloud, ชื่อบริการ, กฎภาษี) → รีวิวทุก 6-12 เดือน
- ทุกไฟล์เป็น Markdown แก้ได้เอง; แก้แล้ว zip ใหม่ (โฟลเดอร์ชื่อ skill ครอบ `SKILL.md` แล้ว `zip -r ชื่อ-skill.skill ชื่อ-skill/`)
- ไฟล์ .skill = zip ที่มี `<ชื่อ-skill>/SKILL.md` อยู่ข้างใน เปิดดู/แก้ได้ทุกเมื่อ
- **อย่าก๊อปไฟล์ .skill ไปวางไว้หลายโฟลเดอร์อีก** — ถ้าต้องการจัดกลุ่มสำหรับดูงาน ให้ทำ shortcut/symlink หรือลิงก์ในเอกสารแทนการก๊อปจริง เพื่อไม่ให้เกิดปัญหาไฟล์ซ้ำแบบที่เจอรอบนี้อีก
