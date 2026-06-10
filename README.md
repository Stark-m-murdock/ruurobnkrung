# รู้รอบกรุง (Ruu Rob Krung) 🏙️

> **Thai Civic AI Assistant — Bangkok government services on LINE OA**  
> BDI National AI Hackathon 2026 · AI for Government Services Track

รู้รอบกรุง helps Bangkok residents navigate government welfare services through a conversational LINE chatbot — powered by a Thai-language RAG pipeline built specifically for the Bangkok administrative context.

**Demo Day: July 25, 2026**

<!-- Add demo gif here after build -->
<!-- ![Demo](assets/demo.gif) -->

---

## The Problem

Bangkok residents frequently miss out on welfare benefits they are entitled to — not because they are ineligible, but because the process is opaque.

- The elderly allowance (เบี้ยยังชีพ) requires visiting the correct สำนักงานเขต — but which one?
- Newborn support grants (เงินอุดหนุนเด็กแรกเกิด 600 บาท/month) require specific forms most parents don't know about
- Unemployment compensation has a **30-day deadline** that most people miss because they don't know it exists

Generic AI assistants (including GPT-4) consistently give wrong answers for Bangkok-specific services because they conflate national government programs with กทม.-administered programs, which use entirely different agencies and procedures.

---

## Solution

A retrieval-augmented generation (RAG) chatbot on LINE OA that:
- Answers in natural Thai — including informal/colloquial phrasing
- Retrieves from a structured knowledge base of **20 high-demand Bangkok government services**
- Uses ThaiLLM (Typhoon-S) which understands กทม. administrative vocabulary
- Cites its source and verification date on every response
- Gracefully says "I don't know — call 1555" when it has no reliable answer

---

## Why ThaiLLM, Not GPT-4

This is the core architectural decision of the project.

**Test query:** `"เงินผู้สูงอายุ กทม. สมัครยังไง"`

| Model | Problem |
|---|---|
| GPT-4 | Describes national program (กรมพัฒนาสังคมฯ). Gives wrong agency. Wrong amount. Doesn't know the age-tiered benefit (600/700/800/1,000 บาท by age band). |
| Typhoon-S (Thai LLM) | Correctly identifies กทม. สำนักงานเขต as the registration point. Returns the age-tiered benefit table. Correct documents. Correct hours. |

Bangkok's welfare system is administered separately from the national government. GPT-4 treats Thailand as a single administrative unit — it isn't. ThaiLLM was selected because it was trained to understand this distinction.

---

## Architecture

```
User (LINE)
    │  Thai message
    ▼
n8n Webhook
    │
    ▼
Query Processing
    ├─ Thai synonym expansion
    │   e.g. "เงินผู้สูงอายุ" → also retrieves "เบี้ยยังชีพ", "600 บาท", "ผู้สูงวัย"
    └─ bge-m3 embedding (Thai multilingual)
    │
    ▼
ChromaDB Vector Store
    │  Top-3 chunks retrieved
    │  Freshness filter: last_verified < 90 days
    └─ Deduplication: max 1 chunk per service
    │
    ▼
3-Tier Confidence Scoring
    ├─ No results → hardcoded fallback ("โทร 1555")
    ├─ Low confidence (<0.5) → retrieve + warn user to verify
    └─ High confidence → full response
    │
    ▼
Typhoon-S Thai LLM
    │  System prompt: factual only, cite source, graceful fallback
    │  Temperature: 0.1 (low — government info, not creative)
    └─ Max 600 tokens (readable on mobile)
    │
    ▼
Response with citation
    ├─ 📅 ข้อมูล ณ วันที่: [verified date]
    ├─ 🔗 แหล่งข้อมูล: [source URL]
    └─ ⚠️ กรุณายืนยันอีกครั้งที่ 1555 ก่อนเดินทาง
    │
    ▼
LINE Messaging API → User
```

---

## Chunking Strategy

Each of the 20 service profiles is split into **4 semantically distinct chunks** — not by token count, but by query intent:

| Chunk | Contains | Optimised for |
|---|---|---|
| `eligibility` | service name + keywords + eligibility criteria | "ใครมีสิทธิ์?" queries |
| `location` | service name + address + hours + phone | "ไปที่ไหน เปิดกี่โมง?" queries |
| `documents` | service name + required documents + online availability | "เตรียมเอกสารอะไร?" queries |
| `benefit` | service name + benefit amount + payment cycle | "ได้เงินเท่าไหร่?" queries |

This means a query about documents retrieves the documents chunk — not a generic service profile that buries the document list in paragraph 4. Precision improves without increasing k.

**Total vectors:** 20 services × 4 chunk types = **80 chunks** in ChromaDB.

---

## Knowledge Base — 20 Bangkok Government Services

Covers the highest-demand services across 6 demographic groups:

| Category | Services |
|---|---|
| ผู้สูงอายุ | เบี้ยยังชีพ (register + confirm + funeral allowance) |
| คนพิการ | บัตรคนพิการ + เบี้ยความพิการ + เงินกู้กองทุนคนพิการ |
| ครอบครัว | เงินอุดหนุนเด็กแรกเกิด + แจ้งเกิด + แจ้งตาย |
| ทะเบียนราษฎร์ | บัตรประชาชน + ย้ายทะเบียนบ้าน |
| สุขภาพ / ประกันสังคม | บัตรทอง (เปลี่ยนหน่วยบริการ) + OPD ฟรี + ประกันสังคม |
| แรงงาน / ธุรกิจ | ขึ้นทะเบียนว่างงาน + จดทะเบียนพาณิชย์ + ใบอนุญาตสุขาภิบาล + ใบอนุญาตก่อสร้าง + โรงเรียนฝึกอาชีพ |

All service data sourced from: `bangkok.go.th`, `data.go.th`, `nhso.go.th`, `sso.go.th`, `dep.go.th`  
Data verification cadence: location/hours every 90 days · eligibility/amounts every 365 days

---

## Stack

| Component | Technology | Why |
|---|---|---|
| Chatbot interface | LINE Messaging API | 47M Thai users on platform — zero installation for users |
| Orchestration | n8n (self-hosted, PM2) | Visual workflow + webhook handling without custom server |
| Vector store | ChromaDB | Lightweight, self-hosted, no API cost |
| Embedding model | BAAI/bge-m3 | Top-3 Thai NLP benchmarks · handles Thai-English code-switching in government docs · free |
| LLM | Typhoon-S-ThaiLLM-8B-Instruct (SCB 10X) | กทม. administrative context · consistent Thai output · BDI judges know this model |
| API layer | FastAPI | Thin retrieval + generation wrapper |
| Infrastructure | Railway / Render | Simple deploy, free tier for demo |

---

## Evaluation Results

> ⏳ **Build phase: June 19 – July 25, 2026**  
> Eval results will be published here after demo day (July 25).

Planned eval:
- Retrieval recall on 30-question test set
- Citation accuracy
- Cost per query (target: < ฿0.10)
- p95 latency (target: < 5 seconds)
- ThaiLLM vs GPT-4 head-to-head on 10 queries (live demo)

---

## Demo Flows (BDI Hackathon)

5 scenarios designed for judge coverage across all demographic groups:

1. **เบี้ยยังชีพผู้สูงอายุ** — elderly woman, non-tech-savvy user (hero story)
2. **เงินอุดหนุนเด็กแรกเกิด** — new parent, time-sensitive, multi-document query
3. **บัตรคนพิการ + เบี้ยความพิการ** — multi-service, follow-up question flow
4. **ขึ้นทะเบียนว่างงาน** — 30-day deadline urgency scenario
5. **จดทะเบียนพาณิชย์** — small business owner, commercial context

---

## Project Context

Built for **BDI National AI Hackathon 2026** — AI for Government Services track.  
Team: สตางค์ (AI/RAG engineer) + เจมส์ (Product engineer)

The core hypothesis: Thai civic AI fails not because Thai LLMs are weak, but because most implementations use generic models without Bangkok-specific knowledge grounding. This project tests whether a narrow, well-grounded RAG system beats a powerful-but-ungrounded general model on local government queries.

Results June 12, 2026.

---

## Repository Structure

```
ruurobnkrung/
├── data/
│   ├── services/          ← 20 service JSON profiles
│   └── embeddings/        ← ChromaDB persistent store
├── src/
│   ├── ingest.py          ← ETL: JSON → chunks → ChromaDB
│   ├── retrieve.py        ← Query expansion + retrieval + dedup
│   ├── generate.py        ← ThaiLLM API call + confidence scoring
│   └── webhook.py         ← FastAPI LINE webhook handler
├── n8n/
│   └── workflow.json      ← n8n export
├── eval/
│   └── test_set.json      ← 30-question eval set (added post-demo)
└── README.md
```

---

## Related Work

- [PolypDB Medical CV](https://github.com/stark-m-murdock/polypdb-cross-modal) — companion project: YOLO26s colonoscopy polyp detection, mAP@50 = 95.12%
- [Jenna OS](https://github.com/stark-m-murdock/jenna-os-skeleton) — the multi-agent autonomous system this chatbot's architecture draws from

---

*Questions? Open an issue or reach out: murdock.builds@gmail.com*
