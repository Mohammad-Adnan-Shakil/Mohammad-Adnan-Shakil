<div align="center">

<img src="./hero.gif" width="100%" alt="Rotating ASCII neural network running a forward pass, next to a terminal: whoami — Mohammad Adnan Shakil, backend + ML engineer"/>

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

<img src="./divider.svg" width="100%"/>

## <img src="https://img.shields.io/badge/01-Experience-E8956D?style=flat-square&labelColor=1a1a1a"/>

<table>
<tr>
<td width="100%">

**Software Engineering Intern · Backend & AI Systems**<br/>
<sub>EdTech AI startup · Remote · Jun – Sep 2026</sub>

- Evaluated 3 voice-AI architectures on latency, cost and production-readiness; selected and shipped the winning approach
- Designed a serverless orchestration layer connecting the company's CRM to a third-party voice-AI provider, where no direct integration existed
- Shipped and verified the full pipeline end to end on AWS **within 3 weeks of joining**

![](https://img.shields.io/badge/AWS_Lambda-1a1a1a?style=flat-square&logo=awslambda&logoColor=E8956D)
![](https://img.shields.io/badge/API_Gateway-1a1a1a?style=flat-square&logo=amazonapigateway&logoColor=E8956D)
![](https://img.shields.io/badge/DynamoDB-1a1a1a?style=flat-square&logo=amazondynamodb&logoColor=E8956D)
![](https://img.shields.io/badge/Node.js-1a1a1a?style=flat-square&logo=nodedotjs&logoColor=7ABFBF)

</td>
</tr>
<tr>
<td>

**Open Source** · [PR #3507](https://github.com/topoteretes/cognee/pull/3507) merged into `topoteretes/cognee` (23k★): mem0 → Cognee migration

</td>
</tr>
</table>

<br/>

<img src="./divider.svg" width="100%"/>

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

<sub>XGBoost + RF blend · 1,900+ rows of real race data · ML served as a separate Flask service</sub>

`Spring Boot` `PostgreSQL` `XGBoost` `Flask` `React` `JWT`

</td>
<td width="50%" valign="top">

### [DRISHTI](https://drishti-ai-ruddy.vercel.app)
<sub>Explainable AI for diabetic retinopathy · SIH26038</sub>

Fundus image → MATLAB quality check → EfficientNet-B4 grades severity → Grad-CAM highlights lesions → referral for doctor review. Offline-first PWA.

![](https://img.shields.io/badge/Target_Sensitivity->90%25-2a4a4a?style=flat-square&labelColor=1a1a1a)
![](https://img.shields.io/badge/Throughput-480_patients/PHC/day-7ABFBF?style=flat-square&labelColor=1a1a1a)

<sub>Targets in progress · throughput modelled in Simulink</sub>
<!-- TODO: replace target badge with verified validation sensitivity / specificity -->

`EfficientNet-B4` `Grad-CAM` `MATLAB` `FastAPI`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Cypher](https://cypher-navy.vercel.app)
<sub>Autonomous 5-agent job intelligence system</sub>

Finds opportunities, researches founders, drafts outreach, tracks replies. Runs on a GitHub Actions cron with no server to maintain.

![](https://img.shields.io/badge/Agents-5-7ABFBF?style=flat-square&labelColor=1a1a1a)
![](https://img.shields.io/badge/Runs_on-Daily_cron-E8956D?style=flat-square&labelColor=1a1a1a)

<sub>Batched scoring instead of per-item LLM calls</sub>

`LangGraph` `FastAPI` `PostgreSQL` `GitHub Actions`

</td>
<td width="50%" valign="top">

### [Pitwall](https://pit-wall-lemon.vercel.app)
<sub>Agentic RAG for F1 race intelligence</sub>

The agent checks whether retrieved context is sufficient before answering and re-retrieves if it isn't, instead of running a fixed pipeline.

![](https://img.shields.io/badge/Faithfulness-0.741→0.815-E8956D?style=flat-square&labelColor=1a1a1a)
![](https://img.shields.io/badge/Context_Precision-0.731→0.812-7ABFBF?style=flat-square&labelColor=1a1a1a)

<sub>RAGAS-evaluated · 85,930 chunks across 70 races · pgvector</sub>

`LangGraph` `pgvector` `Groq` `FastAPI`

</td>
</tr>
</table>

<details>
<summary><b>More projects</b></summary>
<br/>

| Project | What it is |
|:---|:---|
| [**Jurix**](https://github.com/Mohammad-Adnan-Shakil/Jurix) | Mistral 7B fine-tuned with QLoRA on 5,284 instruction pairs from Indian Supreme Court judgements, with an agentic RAG layer |
| [**AutoHire.AI**](https://github.com/Mohammad-Adnan-Shakil/AutohireAI) | Resume screened, scored and emailed in **44.3 s**; rubric enforced in code. Team project, HackSprint MAHE 2026 |
| [**FakeOut AI**](https://github.com/FuncLexa/FakeOut-AI) | Voice deepfake detection on wav2vec2 + spectral features; flags model disagreement as low-confidence. Team project |
| [**bengaluru-commute-agent**](https://github.com/Mohammad-Adnan-Shakil/bengaluru-commute-agent) | Multi-agent commute planner on Google ADK |
| [**commute-memory-agent**](https://github.com/Mohammad-Adnan-Shakil/commute-memory-agent) | Persistent agent memory with CockroachDB vector indexing + MCP. CockroachDB × AWS Hackathon |

</details>
