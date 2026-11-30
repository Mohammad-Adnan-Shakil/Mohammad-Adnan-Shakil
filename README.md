<div align="center">

<img src="./assets/hero.gif" width="100%" alt="Rotating ASCII neural network running a forward pass, next to a terminal: whoami — Mohammad Adnan Shakil, backend + ML engineer"/>

[![Portfolio](https://img.shields.io/badge/Portfolio-1a1a1a?style=for-the-badge&logo=vercel&logoColor=E8956D)](https://portfolio-p2jh.vercel.app)&nbsp;
[![LinkedIn](https://img.shields.io/badge/LinkedIn-1a1a1a?style=for-the-badge&logo=linkedin&logoColor=7ABFBF)](https://linkedin.com/in/mohammadadnanshakil)&nbsp;
[![Email](https://img.shields.io/badge/Email-1a1a1a?style=for-the-badge&logo=gmail&logoColor=E8956D)](mailto:muhammedadnanshakil456@gmail.com)

![](https://img.shields.io/badge/Open_to-2027_Internships-E8956D?style=flat-square&labelColor=1a1a1a)&nbsp;
![](https://img.shields.io/badge/Remote_·_Bengaluru_·_Gulf-2a4a4a?style=flat-square&labelColor=1a1a1a)

</div>

<br/>

<table>
<tr>
<td>

**3rd-year CSE · Presidency University, Bengaluru**

Shipped a production AWS voice-AI pipeline during my internship. Merged PR into [**Cognee**](https://github.com/topoteretes/cognee) (23k★). I build backend + ML systems end to end: model, API, database, deployment.

</td>
</tr>
</table>

<br/>

<img src="./assets/divider.svg" width="100%"/>

## <img src="https://img.shields.io/badge/01-Experience-E8956D?style=flat-square&labelColor=1a1a1a"/>

<table>
<tr>
<td width="100%">

**Software Engineering Intern · Backend & AI Systems**<br/>
<sub>Dyslexia Reading Tutor AI · Remote · Jun – Aug 2026</sub>

<img src="./assets/pipeline.svg" width="100%" alt="HubSpot → API Gateway → AWS Lambda → ElevenLabs → DynamoDB → EventBridge → HubSpot CRM"/>

- Evaluated 3 voice-AI architectures on latency, cost and production-readiness; selected and shipped ElevenLabs
- Found that HubSpot workflows can't drive a telephony vendor directly; built the middleware orchestration layer to bridge them
- Shipped 3 production Node.js Lambdas (call triggering, outcome polling, bi-directional CRM sync) **within 3 weeks of joining**
<!-- TODO: add one measured number, e.g. calls handled, end-to-end latency, or leads synced -->

![](https://img.shields.io/badge/AWS_Lambda-1a1a1a?style=flat-square&logo=awslambda&logoColor=E8956D)
![](https://img.shields.io/badge/API_Gateway-1a1a1a?style=flat-square&logo=amazonapigateway&logoColor=E8956D)
![](https://img.shields.io/badge/DynamoDB-1a1a1a?style=flat-square&logo=amazondynamodb&logoColor=E8956D)
![](https://img.shields.io/badge/EventBridge-1a1a1a?style=flat-square&logo=amazonaws&logoColor=E8956D)
![](https://img.shields.io/badge/Node.js-1a1a1a?style=flat-square&logo=nodedotjs&logoColor=7ABFBF)
![](https://img.shields.io/badge/ElevenLabs-1a1a1a?style=flat-square&logoColor=7ABFBF)

</td>
</tr>
<tr>
<td>

**Open Source** · [PR #3507](https://github.com/topoteretes/cognee/pull/3507) merged into `topoteretes/cognee` (23k★): mem0 → Cognee migration

</td>
</tr>
</table>

<br/>

<img src="./assets/divider.svg" width="100%"/>

## <img src="https://img.shields.io/badge/02-Featured_Projects-7ABFBF?style=flat-square&labelColor=1a1a1a"/>

<table>
<tr>
<td width="50%" valign="top">

### [DeltaBox](https://delta-box.vercel.app)
<sub>AI-powered F1 analytics platform</sub>

Live standings, race calendar, AI race prediction, what-if simulation, race engineer chat. JWT + RBAC built from scratch.

![](https://img.shields.io/badge/MAE-2.272-E8956D?style=flat-square&labelColor=1a1a1a)
![](https://img.shields.io/badge/R²-0.623-E8956D?style=flat-square&labelColor=1a1a1a)
![](https://img.shields.io/badge/Inference-2.5–13_ms-7ABFBF?style=flat-square&labelColor=1a1a1a)

<sub>XGBoost + RF blend · 1,900+ rows of real race data</sub>

`Spring Boot` `PostgreSQL` `XGBoost` `React` `JWT`

</td>
<td width="50%" valign="top">

### [DRISHTI](https://drishti-ai-ruddy.vercel.app)
<sub>Explainable AI for diabetic retinopathy · SIH26038</sub>

Fundus image → MATLAB quality check → EfficientNet-B4 grades severity → Grad-CAM highlights lesions → referral for doctor review. Offline-first PWA.

![](https://img.shields.io/badge/Target_Sensitivity->90%25-2a4a4a?style=flat-square&labelColor=1a1a1a)
![](https://img.shields.io/badge/Throughput-480_patients/PHC/day-7ABFBF?style=flat-square&labelColor=1a1a1a)

<sub>Targets in progress · throughput modelled in Simulink</sub>
<!-- TODO: replace target badge with current validation sensitivity / specificity -->

`EfficientNet-B4` `Grad-CAM` `MATLAB` `FastAPI`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Cypher](https://cypher-navy.vercel.app)
<sub>Autonomous 5-agent job intelligence system</sub>

Finds opportunities, researches founders, drafts outreach, tracks replies. Runs on a GitHub Actions cron with no server to maintain.

![](https://img.shields.io/badge/Groq_API_calls-~15×_fewer-E8956D?style=flat-square&labelColor=1a1a1a)
![](https://img.shields.io/badge/Agents-5-7ABFBF?style=flat-square&labelColor=1a1a1a)

<sub>Batched scoring instead of per-item calls</sub>

`LangGraph` `FastAPI` `PostgreSQL` `GitHub Actions`

</td>
<td width="50%" valign="top">

### [Pitwall](https://pit-wall-lemon.vercel.app)
<sub>Agentic RAG for F1 race intelligence</sub>

The agent checks whether retrieved context is sufficient before answering and re-retrieves if it isn't, instead of running a fixed pipeline.

![](https://img.shields.io/badge/Evaluated_with-RAGAS-7ABFBF?style=flat-square&labelColor=1a1a1a)
<!-- TODO: add RAGAS score badges: faithfulness / answer relevance / context precision -->

<sub>Retrieval-sufficiency loop over pgvector</sub>

`LangGraph` `pgvector` `Groq` `FastAPI`

</td>
</tr>
</table>

<details>
<summary><b>More projects</b></summary>
<br/>

| Project | What it is |
|:---|:---|
| [**Jurix**](https://github.com/Mohammad-Adnan-Shakil/Jurix) | QLoRA fine-tuned LLM on Indian court judgements, with an agentic RAG layer |
| [**AutoHire.AI**](https://github.com/Mohammad-Adnan-Shakil/AutohireAI) | Resume screened, scored and emailed in **44.3 s**; rubric enforced in code. Team project, HackSprint MAHE 2026 |
| [**FakeOut AI**](https://github.com/FuncLexa/FakeOut-AI) | Voice deepfake detection on wav2vec2 + spectral features; flags model disagreement as low-confidence. Team project |
| [**bengaluru-commute-agent**](https://github.com/Mohammad-Adnan-Shakil/bengaluru-commute-agent) | Multi-agent commute planner on Google ADK |

</details>

<br/>

<img src="./assets/divider.svg" width="100%"/>

## <img src="https://img.shields.io/badge/03-Stack-E8956D?style=flat-square&labelColor=1a1a1a"/>

<div align="center">

<img src="https://skillicons.dev/icons?i=java,python,js,spring,fastapi,nodejs&theme=dark" /><br/><br/>
<img src="https://skillicons.dev/icons?i=pytorch,sklearn,aws,postgres,react,tailwind&theme=dark" />

<br/><br/>

![](https://img.shields.io/badge/XGBoost-1a1a1a?style=flat-square&logoColor=E8956D)
![](https://img.shields.io/badge/Hugging_Face_·_QLoRA-1a1a1a?style=flat-square&logo=huggingface&logoColor=E8956D)
![](https://img.shields.io/badge/LangGraph-1a1a1a?style=flat-square&logo=langchain&logoColor=7ABFBF)
![](https://img.shields.io/badge/pgvector-1a1a1a?style=flat-square&logo=postgresql&logoColor=7ABFBF)
![](https://img.shields.io/badge/DynamoDB-1a1a1a?style=flat-square&logo=amazondynamodb&logoColor=E8956D)

</div>

<br/>

<img src="./assets/divider.svg" width="100%"/>

## <img src="https://img.shields.io/badge/04-Recognition-7ABFBF?style=flat-square&labelColor=1a1a1a"/>

| | |
|:---|:---|
| **Build with TRAE** | 5th place · CentSight AI, financial decision simulator |
| **FusionX Hackathon 2026** | Top score in first technical round · FakeOut AI |
| **Smart India Hackathon 2026** | DRISHTI · SIH26038 · MathWorks |

<br/>

<div align="center">
<sub>Bengaluru · <a href="https://portfolio-p2jh.vercel.app">portfolio-p2jh.vercel.app</a></sub>
</div>
