# Guilherme Pessoa

**Founding Engineer · Applied AI & LLM Systems · Java & TypeScript · Cloud (GCP, AWS)**\
Lisbon, Portugal

I take AI products from idea to production: pick the model with a benchmark, prove the quality with evals, and own the backend and cloud underneath. Today I'm the founding engineer at an early-stage startup, working directly with the CEO. Before that, 5+ years of backend and integration work for banking and UK energy.

[![LinkedIn](assets/badges/linkedin.svg)](https://www.linkedin.com/in/guilhermep-c/)

---

### Highlights

- **AI SaaS from zero to launch.** Founding engineer at [ScanFatura](https://scanfatura.com), an AI invoice-extraction SaaS on Google Cloud. Picked the LLM through an 8-model benchmark at about half the runner-up's cost and deleted ~8,200 lines of OCR code.
- **Eval-driven LLM quality.** Built an evaluation harness that lifted transaction-parsing accuracy from 56–78% to 93–100% across 4 test sets ([money-flow](https://github.com/guithepc/money-flow)).
- **Measured RAG in production.** Hybrid-search RAG with recall@5 of 96% and MRR of 0.88, at US$0.011 per question with prompt caching ([rag-acelera](https://github.com/guithepc/rag-acelera)).
- **Legacy modernization at bank scale.** Migrated 100+ endpoints from IBM Integration Bus to Apache Camel for Santander Insurance.

### AI products I built

| Project | What it does | How the AI part is proven |
|---|---|---|
| [**money-flow**](https://github.com/guithepc/money-flow) | Voice-first personal finance app: say "spent 25 at the supermarket" and it becomes a transaction. Java 25, Spring Boot 4, PostgreSQL, React PWA and a Telegram bot. | Whisper + GPT parsing, eval harness on 4 test sets, 330+ automated tests, CI on every PR |
| [**rag-acelera**](https://github.com/guithepc/rag-acelera) · [live](https://chat.aceleradev.com.br) | Sales chat for my developer-education brand, Acelera Dev. Python, FastAPI, Claude, Postgres + pgvector. | Retrieval strategy chosen by eval, RAG compared against whole-base-in-prompt on cost, grounding checks |
| **Acelera Plano** *(private)* · [live](https://plano.aceleradev.com.br) | AI-generated tech career plans. TypeScript monorepo on the Claude API with three architectures. | LLM-as-judge across 9 personas, 36 s median, ~US$0.09 per plan |
| [**mentor-prompt**](https://github.com/guithepc/mentor-prompt) | A prompt that turns Claude into a technical mentor that makes you reason instead of handing you the answer. | Used by the community: ![stars](https://img.shields.io/github/stars/guithepc/mentor-prompt?style=flat-square&label=stars) |
| [**kindle-claude**](https://github.com/guithepc/kindle-claude) | An old Kindle turned into a desk dashboard showing what Claude Code is doing and how much of the usage window is left. | Claude Code hooks and statusline |

### Products in production

- [**acelera-results**](https://github.com/guithepc/acelera-results): interactive 3D globe with real career outcomes of Acelera Dev students. React, Mapbox GL, Java/Quarkus. [Live](https://resultados.aceleradev.com.br)
- [**video-ideas-kanban**](https://github.com/guithepc/video-ideas-kanban): public board where the community suggests and votes on video ideas, behind a WAF with automated deploys. Spring Boot, React, PostgreSQL. [Live](https://ideias.pctheone.com)
- [**hub-acelera**](https://github.com/guithepc/hub-acelera): 3D showcase of the projects built by the Acelera Dev community. [Live](https://hub.aceleradev.com.br)

### Videos

I teach on YouTube (in Portuguese) how I build and ship with AI agents.

<table>
  <tr>
    <td width="50%">
      <a href="https://www.youtube.com/watch?v=3L5WKDe_mdo"><img src="https://img.youtube.com/vi/3L5WKDe_mdo/hqdefault.jpg" alt="How I automate everything with Hermes Agent" width="100%"></a><br>
      <sub><b>How I automate everything with Hermes Agent</b></sub>
    </td>
    <td width="50%">
      <a href="https://www.youtube.com/watch?v=BNKIEr8WLhg"><img src="https://img.youtube.com/vi/BNKIEr8WLhg/hqdefault.jpg" alt="How I ship my side projects, from zero to deploy" width="100%"></a><br>
      <sub><b>How I ship my side projects, from zero to deploy</b></sub>
    </td>
  </tr>
</table>

### Tech stack

**AI**

![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=claude&logoColor=white)
![Anthropic API](https://img.shields.io/badge/Anthropic_API-191919?style=for-the-badge&logo=anthropic&logoColor=white)
![OpenAI API](assets/badges/openai-api.svg)
![Whisper](assets/badges/whisper.svg)
![pgvector](https://img.shields.io/badge/pgvector-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![Document AI](https://img.shields.io/badge/Document_AI-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)

**Backend**

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Quarkus](https://img.shields.io/badge/Quarkus-4695EB?style=for-the-badge&logo=quarkus&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)

**Cloud & DevOps**

![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![AWS](assets/badges/aws.svg)
![OpenTofu](https://img.shields.io/badge/OpenTofu-FFDA18?style=for-the-badge&logo=opentofu&logoColor=black)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=for-the-badge&logo=terraform&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![OpenShift](https://img.shields.io/badge/OpenShift-EE0000?style=for-the-badge&logo=redhatopenshift&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Traefik](https://img.shields.io/badge/Traefik-24A1C1?style=for-the-badge&logo=traefikproxy&logoColor=white)

### Currently

- Founding Engineer at Yomatico, building [ScanFatura](https://scanfatura.com): snap a photo of any invoice, Portuguese or foreign, and the data lands in the right spreadsheet, ready for the accountant. I own the AI pipeline, the Google Cloud infrastructure, security and product.
- Teaching what I build on [YouTube](https://www.youtube.com/@pctheone).
