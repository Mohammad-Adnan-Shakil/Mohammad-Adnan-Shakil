<div align="center">

## Mohammad Adnan Shakil

**Backend · ML Engineering · AI Systems**

[![Portfolio](https://img.shields.io/badge/PORTFOLIO-1a1a1a?style=for-the-badge&labelColor=1a1a1a&color=E8956D)](https://portfolio-p2jh.vercel.app)&nbsp;
[![LinkedIn](https://img.shields.io/badge/LINKEDIN-1a1a1a?style=for-the-badge&logo=linkedin&labelColor=1a1a1a&color=1a1a1a&logoColor=7ABFBF)](https://linkedin.com/in/mohammadadnanshakil)&nbsp;
[![Mail](https://img.shields.io/badge/EMAIL-1a1a1a?style=for-the-badge&logo=gmail&labelColor=1a1a1a&color=1a1a1a&logoColor=E8956D)](mailto:muhammedadnanshakil456@gmail.com)

![](https://img.shields.io/badge/Open_to-2027_Internships_·_Remote_/_Bengaluru_/_Gulf-E8956D?style=flat-square&labelColor=1a1a1a&color=E8956D)

</div>

3rd-year CSE at Presidency University, Bengaluru. Shipped a production AWS voice-AI pipeline during my internship. Merged PR into [Cognee](https://github.com/topoteretes/cognee) (23k★). I build backend + ML systems end to end: model, API, database, deployment.

---

### Experience

**Software Engineering Intern · Backend & AI Systems** · Dyslexia Reading Tutor AI · Remote · Jun – Aug 2026

- Evaluated 3 voice-AI architectures on latency, cost and production-readiness; selected and shipped ElevenLabs
- Designed the serverless pipeline: HubSpot → API Gateway → AWS Lambda → ElevenLabs → DynamoDB → EventBridge → HubSpot CRM sync
- Found that HubSpot workflows can't drive a telephony vendor directly; built the middleware orchestration layer to bridge them
- Shipped 3 production Node.js Lambdas (call triggering, outcome polling, bi-directional CRM sync) within 3 weeks of joining
<!-- TODO: add one measured number here, e.g. calls handled, end-to-end latency, or leads synced -->

`AWS Lambda` `API Gateway` `DynamoDB` `EventBridge` `ElevenLabs` `HubSpot` `Node.js`

**Open Source** · [PR #3507](https://github.com/topoteretes/cognee/pull/3507) merged into topoteretes/cognee (23k★): mem0 → Cognee migration

---

### Featured Projects

**[DeltaBox](https://delta-box.vercel.app)** · AI-powered F1 analytics platform

Full-stack F1 platform: live standings, race calendar, AI race prediction, what-if simulation, race engineer chat. JWT + RBAC built from scratch.

- Blended XGBoost + Random Forest model: **MAE 2.272 · R² 0.623** on 1,900+ rows of real race data (Jolpica API)
- Inference **2.5–13 ms** per prediction

`Spring Boot` `PostgreSQL (Neon)` `XGBoost` `Random Forest` `Python` `React` `Tailwind` `JWT`

---

**[DRISHTI](https://drishti-ai-ruddy.vercel.app)** · Explainable AI for diabetic retinopathy screening · `SIH 2026 · SIH26038 · MathWorks`

Health worker uploads a fundus image → MATLAB quality check → EfficientNet-B4 grades DR severity → Grad-CAM highlights lesions → referral generated for doctor review. Offline-first PWA. Throughput of 480 patients/PHC/day modelled in Simulink.

- Targets (in progress): sensitivity >90%, specificity >85% for referable DR (Grade 2+)
- Data: APTOS 2019 · IDRiD · DRIVE · Messidor-2
<!-- TODO: replace targets with current validation sensitivity / specificity once measured -->

`EfficientNet-B4` `Grad-CAM` `MATLAB` `Simulink` `FastAPI` `NeonDB` `React PWA`

---

**[Cypher](https://cypher-navy.vercel.app)** · Autonomous 5-agent job intelligence system

Finds opportunities, researches founders, drafts outreach, tracks replies. Runs on a GitHub Actions cron with no server to maintain. Batched scoring cut Groq API calls by ~15×.

`LangGraph` `FastAPI` `PostgreSQL` `Gmail API` `GitHub Actions` `Groq`

---

**[Pitwall](https://pit-wall-lemon.vercel.app)** · Agentic RAG for F1 race intelligence

The agent checks whether retrieved context is sufficient before answering, and re-retrieves if not, instead of running a fixed pipeline. Evaluated with RAGAS.
<!-- TODO: add RAGAS scores: faithfulness / answer relevance / context precision -->

`LangGraph` `pgvector` `Groq` `RAGAS` `FastAPI` `React`

---

**More:** [Jurix](https://github.com/Mohammad-Adnan-Shakil/Jurix) (QLoRA fine-tuned LLM on Indian court judgements) · [AutoHire.AI](https://github.com/Mohammad-Adnan-Shakil/AutohireAI) (resume screened, scored and emailed in 44.3 s; team project, HackSprint MAHE 2026) · [FakeOut AI](https://github.com/FuncLexa/FakeOut-AI) (wav2vec2 voice deepfake detection; team project) · [bengaluru-commute-agent](https://github.com/Mohammad-Adnan-Shakil/bengaluru-commute-agent) (Google ADK multi-agent planner)

---

### Stack

**Languages** · Java · Python · JavaScript
**Backend** · Spring Boot · FastAPI · Node.js · AWS Lambda · API Gateway
**ML / AI** · XGBoost · scikit-learn · PyTorch · Hugging Face (QLoRA / PEFT) · LangGraph
**Data** · PostgreSQL · pgvector · DynamoDB
**Frontend** · React · Tailwind

---

### Recognition

- **Build with TRAE:** 5th place (CentSight AI, financial decision simulator)
- **FusionX Hackathon 2026:** top score in first technical round (FakeOut AI)
- **Smart India Hackathon 2026:** DRISHTI, SIH26038 (MathWorks)
