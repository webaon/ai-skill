# Pro Skills Suite — คู่มือชุด Skill ทั้งหมด (34 ตัว)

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

### ⚙️ Layer 3 — Technical: การตัดสินใจเชิงเทคนิค (11 ตัว)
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
| `pro-desktop-packaging` | เลือก shell (Electron/Tauri), sign+notarize บน macOS, sign+MSI/Inno/NSIS บน Windows, auto-update, CI build matrix | ทำตัวติดตั้งคลิกเดียว macOS/Windows, เจอ Gatekeeper/SmartScreen เตือน, ตั้ง auto-update |

### 🎬 Layer 4 — Media: Video/Audio Production (7 ตัว)
| Skill | หน้าที่ | ใช้เมื่อ |
|---|---|---|
| `pro-video-editing` | EDL-first editing, ffmpeg, B-roll (รวม context-aware), beat-sync, asset management, แก้ project file ของ NLE โดยตรง (เช่น CapCut draft_content.json) พร้อมกฎกันไฟล์พังจาก schema drift | ตัด/รวม/resize วิดีโอ, ใส่ B-roll, เตรียมไฟล์ลง TikTok/Reels/YouTube, สั่งแก้ไทม์ไลน์ CapCut ผ่านไฟล์ draft โดยตรง |
| `pro-audio-post` | cleanup (noise/hum/echo/wind/click), voice chain, ตัด dead air/เอ่อ/หายใจ, ducking, loudness | เสียงพากย์/อัดไม่ดี, ต้อง balance เพลงกับเสียงพูด |
| `pro-subtitle-captioning` | Whisper/whisperX, timing rules ภาษาไทย, karaoke/word-highlight (ASS), แปลหลายภาษา | ทำซับ/แคปชั่น, transcribe พร้อม timestamp, แปลซับ |
| `pro-color-motion` | correction→grading, WB/exposure/LUT, lower thirds, motion principles, Thai text rendering | ภาพเหลือง/มืด/ซีด, ใส่ look/LUT, ทำ title/lower-third/animation |
| `pro-video-storytelling` | Hook/Build-up/Climax/CTA, retention pacing, script NLP, repurposing ยาว→สั้น | วางโครงสร้าง/เขียนสคริปต์วิดีโอ, ทำไมคนดูหลุดกลางคลิป |
| `pro-media-ai-pipeline` | detection stack (scene/face/speaker/silence/emotion/highlight/object/OCR), speech AI, สถาปัตยกรรม AI editor | สร้างฟีเจอร์ตัดคลิปอัตโนมัติ/auto-highlight/auto-reframe |
| `pro-premiere-panel` | สร้าง panel/extension ใน Premiere Pro (CEP/UXP, ExtendScript, ppro/QE DOM), ปุ่มสั่งตัด/caption/resize/transition/export ที่คุมแอปที่รันอยู่จริง | สร้าง panel แบบ ii23-pr, ปุ่มใน Premiere ที่สั่งตัดต่อ, ดีบัก ExtendScript/CEP |

### 🧩 Layer 5 — Psychology & Persuasion: ทำไมคนตัดสินใจแบบนั้น (1 ตัว)
| Skill | หน้าที่ | ใช้เมื่อ |
|---|---|---|
| `psychology-expert` | จิตวิทยาประยุกต์รวมทุกศาสตร์ในตัวเดียว — ขาย/ผู้บริโภค/ตั้งราคา, เจรจาต่อรอง, จิตวิทยาการเงิน, behavioral design (Fogg/Hooked), UX & AI-human trust, dark patterns, จิตวิทยาองค์กร/ภาวะผู้นำ, การเปลี่ยนแปลงองค์กร, cognitive biases, nudge theory, gamification, storytelling — มี mode (Practitioner/End-user/Educator) และ ethical guardrail ในตัว | คำถามใดๆ ว่า "ทำไมคนถึงตัดสินใจ/ซื้อ/เชื่อใจ/ต่อต้าน/เปลี่ยนแปลง" แม้ไม่มีคำว่า "จิตวิทยา" — เลือก reference file ให้เองตามเคส |

> เดิมชั้นนี้เป็น 6 skill แยก (cognitive-biases, nudge-theory, behavioral-design, behavioral-finance, sales-psychology, ai-human-behavior) — ถูกแทนที่ด้วย `psychology-expert` ตัวเดียวที่ครอบคลุมกว่าเดิมและมี guardrail จริยธรรมในตัว (ดูหัวข้อ "ที่มาของชุดนี้" ด้านล่าง)

### 🏢 Layer 6 — Vertical Playbook: จำลองทีมงานเฉพาะธุรกิจ (1 ตัว)
| Skill | หน้าที่ | ใช้เมื่อ |
|---|---|---|
| `senior-consultant` | จำลองทีมที่ปรึกษาการเงิน/ประกันไทยครบวงจร — วางแผนการเงินสไตล์ CFP, วิเคราะห์ความจำเป็นประกัน (HLV/DIME/FNA) ด้วยสคริปต์คำนวณจริง, sales methodology (SPIN/Challenger), การตลาดดิจิทัล, ออกแบบระบบ AI — มี Advisor Mode/Client Mode, workflow บังคับ 8 ขั้น, กรอบ Data Confidence 🟢🟡🔴 | งานวางแผนการเงิน/ประกัน/วิเคราะห์เคสลูกค้า/สคริปต์ขายของธุรกิจไทยโดยตรง — โหลดตัวนี้ตัวเดียวพอ |

> เดิมชั้นนี้คือ `ai-consulting-firm` — ถูกแทนที่ด้วย `senior-consultant` ที่ domain เดียวกันแต่มีสคริปต์คำนวณจริง (financial_calc.py, retirement_projection.py) และเทมเพลตรายงานที่ ai-consulting-firm ไม่มี

---

## เลือก skill ยังไงเมื่อดูซ้อนกัน (กันความสับสนที่พบบ่อย)

หลาย skill ในชุดนี้ "ฟังดูใกล้กัน" แต่ตอบคนละคำถาม ยึดหลักนี้:

| ถ้าโจทย์คือ... | ใช้ตัวนี้ | ไม่ใช่ตัวนี้ |
|---|---|---|
| กำลังจะรีวิว/แย้งแผนหรือการตัดสินใจที่มีอยู่แล้ว | `psychology-expert` (มุม cognitive-biases) | `pro-analysis-planning` (นั่นคือตัวสร้างแผน ไม่ใช่ตัวแย้ง) |
| ต้องคุยตามงาน/ปิดดีลจริง | `pro-sales-outreach` | `psychology-expert` (เสริมเมื่อดีลติดขัดจริงๆ เท่านั้น) |
| ลูกค้ากลัวขาดทุน/ลังเลเรื่องเงิน | `psychology-expert` (มุม financial-psychology) | `pro-business-advisor` (นั่นคือเลขของเรา ไม่ใช่จิตวิทยาลูกค้า) |
| user ไม่กลับมาใช้ฟีเจอร์/แอป | `psychology-expert` (มุม behavioral-design) | `pro-marketing-planner` (นั่นคือการหาลูกค้าใหม่ ไม่ใช่พฤติกรรมในระบบ) |
| ออกแบบ default/ลำดับตัวเลือกในฟอร์มหรือหน้าราคา | `psychology-expert` (มุม nudge/emerging) | `pro-document-crafting` (นั่นคือจัดรูปแบบเอกสาร ไม่ใช่ตัดสินใจเรื่อง default) |
| chatbot/agent ที่ user ไม่เชื่อหรือไม่ยอมใช้ | `psychology-expert` (มุม tech-design) | `pro-ai-agent-architecture` (นั่นคือกลไกเบื้องหลัง ไม่ใช่ความเชื่อใจของ user) — งานใหญ่มักต้องใช้คู่กัน |
| งานประกัน/การเงินไทยที่มีหลายมิติในตัวเดียว | `senior-consultant` | ประกอบ business-advisor + sales-outreach + document-crafting เอง (ซ้ำซ้อนและเปลืองงบ token) |
| เคสประกัน/การเงินที่ลูกค้าลังเลเชิงจิตวิทยาลึกๆ | `senior-consultant` + `psychology-expert` คู่กัน (คู่เดียวในชุดที่ตั้งใจให้โหลดพร้อมกัน) | ใช้ senior-consultant อย่างเดียวถ้าแค่วิเคราะห์เคสปกติ — เพิ่ม psychology-expert เฉพาะเมื่อต้องเจาะจิตวิทยาจริงๆ |
| สร้าง panel/ปุ่มใน Premiere Pro ที่คุมแอปที่รันอยู่ | `pro-premiere-panel` | `pro-video-editing` (นั่นคือประมวลผลไฟล์นอกแอป ไม่ใช่คุมแอปที่รันอยู่จริง) |
| ทำตัวติดตั้งคลิกเดียวส่งให้ลูกค้า/ผู้ใช้ | `pro-desktop-packaging` | `pro-docker-cicd`/`pro-cloud-deployment` (นั่นคือ server/container ไม่ใช่เครื่องผู้ใช้) |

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
**อย่าให้ agent เลือกเองจาก 34 ตัว** — assign แบบ fix ใน config ต่อ role:

| Agent | Skills |
|---|---|
| PO / Analyst | analysis-planning, document-crafting |
| SA / Architect | system-architecture, database-multitenancy, auth-design |
| DEV | coding-workflow, context-economy (+ technical skill ตาม work order) |
| QA | coding-workflow, security-performance |
| DevOps | docker-cicd, cloud-deployment, monitoring-observability |
| Release / Packaging | desktop-packaging |
| Editing-tool builder | premiere-panel (+ video-editing สำหรับ judgment เรื่องตัดต่อร่วมกัน) |
| Sales / CRM | sales-outreach (+ psychology-expert เฉพาะดีลที่ติดขัดจริง) |
| Growth / Product | psychology-expert |
| ทุก agent ที่รันยาว | + hard-task-execution |
| ตอนออกแบบ orchestrator เอง | ai-agent-architecture (+ psychology-expert ถ้าเจอ end user) |
| ที่ปรึกษาประกัน/การเงินไทย | senior-consultant (+ psychology-expert เมื่อเคส escalate) |

วิธี inject: อ่านเนื้อ SKILL.md ต่อท้าย system prompt ของ agent นั้นๆ หรือใช้กลไก skill loading ของ framework ที่ใช้

---

## กฎการใช้งาน (สรุปจาก pro-skill-router)

1. **งาน trivial → โหลดศูนย์ตัว** ตอบเลย
2. **Budget: 1 meta + 1-2 domain, เพดาน 4 ตัวต่องาน** — ต้องการตัวที่ 5 = งานควรแตกเป็นเฟส แล้วโหลดต่อเฟส (ยกเว้น `senior-consultant` ที่นับเป็น 1 การโหลดจบในตัว จับคู่ได้กับ `psychology-expert` เท่านั้น)
3. **โหลดตัวที่เป็นเจ้าของ "การตัดสินใจตอนนี้"** ไม่ใช่ทุกชั้นที่ระบบแตะ — แต่ละ skill มี cross-reference ชี้ตัวถัดไปเมื่อถึงขั้นตอนนั้น
4. **คู่ที่ห้ามชน:** work-quality ⛔ hard-task-execution / ดีลรายตัว → sales, แคมเปญ → marketing, ลูกค้าเดิม → customer-comms
5. **คู่ที่มักสับสน (ดูตารางด้านบน):** psychology-expert ↔ analysis-planning, psychology-expert ↔ sales-outreach, psychology-expert ↔ business-advisor, psychology-expert ↔ marketing-planner, psychology-expert ↔ document-crafting, psychology-expert ↔ ai-agent-architecture
6. **คู่เดียวที่ตั้งใจให้โหลดพร้อมกัน:** `senior-consultant` + `psychology-expert` (workflow/ตัวเลข + จิตวิทยาเชิงลึก) สำหรับเคสประกัน/การเงินที่ซับซ้อน
7. Skill ที่ trigger ผิดบ่อย → แก้ที่ description ไม่ใช่เนื้อหา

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
9. พบว่าไฟล์ .skill ชุดเดียวกันถูกก๊อปกระจายอยู่หลายโฟลเดอร์ (business/, Sass/, context/, ไฟล์หลวมใน VDO/ และ root, backup เก่าใน files-skill-วิธีใช้งาน/) — รวมเป็นแหล่งเดียวที่ `pro-skills-suite/` แล้วลบสำเนาซ้ำทั้งหมด และเพิ่ม Layer 5 (6 psychology skills จากโฟลเดอร์ Sales Psychology เดิม) + Layer 6 (`ai-consulting-firm`) เข้าชุดเป็นครั้งแรก รวมเป็น 37 skill
10. คุณเพิ่ม `psychology-expert.skill` และ `senior-consultant.skill` เข้ามาใหม่ — ตรวจแล้วพบว่าเป็นเวอร์ชันที่ครอบคลุมและมีคุณภาพกว่าของเดิม: `psychology-expert` รวม 6 skill ใน Layer 5 เดิมเป็นตัวเดียว (พร้อม mode + ethical guardrail), `senior-consultant` แทนที่ `ai-consulting-firm` ด้วยสคริปต์คำนวณจริงและเทมเพลตรายงาน — จึงแทนที่ของเดิมทั้ง 7 ไฟล์ (6+1) ด้วย 2 ไฟล์นี้ เหลือรวม 32 skill และอัปเดต router ให้มีกฎจับคู่ psychology-expert × senior-consultant โดยเฉพาะ
11. มีคนถามว่า Claude คุม CapCut ได้ไหม (แก้ `draft_content.json` ตรงๆ) — เพิ่ม section ใหม่ใน `pro-video-editing` ครอบคลุมเทคนิคนี้พร้อมกฎกันไฟล์พังจาก schema drift (backup ก่อนเขียนทุกครั้ง, ห้ามเชื่อ schema จากความจำ, verify จริงคือเปิดแอปเท่านั้น)
12. เทียบกับ product จริง ("Edit Kit CapCut + Premiere Pro") พบ 2 ช่องว่างที่เป็นคนละ technical domain ไปเลย — เพิ่ม **`pro-premiere-panel`** (Layer 4: Adobe Premiere Pro panel/extension development, CEP/UXP, ExtendScript, ppro/QE DOM) และ **`pro-desktop-packaging`** (Layer 3: cross-platform installer, macOS notarization, Windows code signing, auto-update) รวมเป็น **34 skill**

---

## บำรุงรักษาชุด

- เจอ skill trigger ผิดหรือไม่ trigger → ปรับ description ให้ pushy ขึ้นหรือแคบลง (description คือกลไก trigger หลัก)
- เนื้อหาเทคนิคมีวันหมดอายุ (ราคา cloud, ชื่อบริการ, กฎภาษี) → รีวิวทุก 6-12 เดือน
- ทุกไฟล์เป็น Markdown แก้ได้เอง; แก้แล้ว zip ใหม่ (โฟลเดอร์ชื่อ skill ครอบ `SKILL.md` แล้ว `zip -r ชื่อ-skill.skill ชื่อ-skill/`)
- ไฟล์ .skill = zip ที่มี `<ชื่อ-skill>/SKILL.md` (และ references/scripts/assets ถ้ามี) อยู่ข้างใน เปิดดู/แก้ได้ทุกเมื่อ
- **อย่าก๊อปไฟล์ .skill ไปวางไว้หลายโฟลเดอร์อีก** — ถ้าต้องการจัดกลุ่มสำหรับดูงาน ให้ทำ shortcut/symlink หรือลิงก์ในเอกสารแทนการก๊อปจริง เพื่อไม่ให้เกิดปัญหาไฟล์ซ้ำแบบที่เจอรอบนี้อีก
- ถ้ามีไฟล์ .skill ใหม่โผล่มาแทนที่ของเดิม (เช่นรอบนี้) → เทียบเนื้อหาก่อนเสมอว่าเป็น superset จริงหรือแค่คนละมุม ถ้าเป็น superset ให้แทนที่และลบของเก่า ถ้าคนละมุมให้เก็บทั้งคู่แล้วเพิ่มกฎแยกใน router
