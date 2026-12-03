A little about how I build
I'm a Computer Science undergraduate at KIIT University (2023–2027). I've also worked as a Full Cycle Developer at Skill Wanderer, contributing to product features in an Agile environment and collaborating through Jira-based workflows.

I enjoy working where AI meets software engineering: connecting models to data, designing the backend around them, testing whether the output is useful, and building an interface people can actually use.
<details>
  <summary><b>What matters to me when I build an AI product</b></summary>
  <br />
  <ul>
    <li><b>Grounded answers:</b> retrieval should bring useful context, not just more text.</li>
    <li><b>Evaluation:</b> test cases and repeatable checks matter more than saying a model is accurate.</li>
    <li><b>Useful workflows:</b> an agent should complete a meaningful task, not simply demonstrate a prompt.</li>
    <li><b>Engineering fundamentals:</b> APIs, data flow, error handling, maintainability, and deployment are part of the product.</li>
  </ul>
</details><details>
  <summary><b>What I'm working towards</b></summary>
  <br />
  - Building stronger RAG and retrieval evaluation workflows.  
  - Exploring multi-agent systems and real-time voice AI.  
  - Improving backend, API, and full-stack engineering skills.  
  - Learning how early-stage teams turn prototypes into useful products.
</details>Projects worth opening
Pick a project below to expand the build notes. Each repository button points directly to the project — no placeholder links.
<details open>
  <summary><b>01 · Agentic RAG System — from documents to grounded answers</b></summary>
  <br />
  An iterative Retrieval-Augmented Generation system developed across **five versions**, with each version addressing limitations in retrieval, context handling, and response quality. The current repository documents a service-oriented architecture with FastAPI, Gemini, ChromaDB, BM25 retrieval, FlashRank reranking, PostgreSQL, Redis, Celery, and Docker Compose.
  Retrieval flow
  <p align="center">
    <code>DOCUMENTS</code> → <code>CHUNKING</code> → <code>EMBEDDINGS</code> → <code>HYBRID RETRIEVAL</code> → <code>RERANKING</code> → <code>GROUNDED ANSWER</code>
  </p>
  What I focused on
- Iterating on the pipeline instead of treating the first implementation as final.
- Combining dense retrieval with BM25 and a reranking stage.
- Testing the RAG workflow against 15 test cases.
- Structuring the application with API, background processing, storage, and test components.
  Core stack: Python · FastAPI · Google Gemini · ChromaDB · BM25 · FlashRank · PostgreSQL · Redis · Celery · Docker
  <p>
    <a href="https://github.com/logicalaryan/Rag"><img src="https://img.shields.io/badge/OPEN%20REPOSITORY-0D1117?style=for-the-badge&logo=github&logoColor=00F0FF" alt="Open RAG repository" /></a>
    <a href="https://github.com/logicalaryan/Rag/blob/main/README.md"><img src="https://img.shields.io/badge/READ%20ARCHITECTURE-1F6FEB?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Read RAG architecture" /></a>
  </p>
</details><details>
  <summary><b>02 · Browser Automation Agent — natural language to browser actions</b></summary>
  <br />
  A JavaScript agent that accepts a website URL and a task in natural language, starts a Browserbase browser session, and uses Stagehand with Gemini to execute the requested workflow.
  What makes it interesting
- Uses an LLM-driven browser interaction layer rather than relying only on fixed selectors.
- Accepts a URL and task through a command-line interaction loop.
- Handles task-level errors and closes the browser session during cleanup.
  Core stack: JavaScript · Stagehand · Browserbase · Google Gemini · Node.js
  <p>
    <a href="https://github.com/logicalaryan/Web-Ai-Agent"><img src="https://img.shields.io/badge/OPEN%20REPOSITORY-0D1117?style=for-the-badge&logo=github&logoColor=00F0FF" alt="Open browser agent repository" /></a>
    <a href="https://github.com/logicalaryan/Web-Ai-Agent/blob/main/agent.js"><img src="https://img.shields.io/badge/VIEW%20MAIN%20FILE-1F6FEB?style=for-the-badge&logo=javascript&logoColor=white" alt="View browser agent source" /></a>
  </p>
</details><details>
  <summary><b>03 · AI Travel Planner — specialist agents working together</b></summary>
  <br />
  A multi-agent travel-planning prototype built with Google ADK and Gemini. A central agent coordinates specialist agents for **flights, hotels, weather, and attractions**, then combines their outputs into a travel plan.
  What happens behind the scenes
- A coordinator delegates requests to specialist agents.
- Flight and hotel agents query local JSON datasets.
- A remote weather agent provides forecast information.
- The system combines the results into a cohesive itinerary.
  <i>Note: flight and hotel information currently comes from project datasets, not live booking or airline APIs.</i>

  Core stack: Python · Google ADK · Gemini · A2A agents · JSON
  <p>
    <a href="https://github.com/logicalaryan/AI-Agents-Travel-Planner-"><img src="https://img.shields.io/badge/OPEN%20REPOSITORY-0D1117?style=for-the-badge&logo=github&logoColor=00F0FF" alt="Open travel planner repository" /></a>
    <a href="https://github.com/logicalaryan/AI-Agents-Travel-Planner-/blob/main/agent.py"><img src="https://img.shields.io/badge/VIEW%20MAIN%20FILE-1F6FEB?style=for-the-badge&logo=python&logoColor=white" alt="View travel planner source" /></a>
  </p>
</details>Tools I use
Languages
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java" />
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
<img src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++" />
<img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white" alt="SQL" />

GenAI, RAG & Agents
<img src="https://img.shields.io/badge/Google_Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" alt="Google Gemini" />
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=chainlink&logoColor=white" alt="LangChain" />
<img src="https://img.shields.io/badge/ChromaDB-EA4D2D?style=flat-square" alt="ChromaDB" />
<img src="https://img.shields.io/badge/Google_ADK-4285F4?style=flat-square&logo=google&logoColor=white" alt="Google ADK" />
<img src="https://img.shields.io/badge/Stagehand-111827?style=flat-square" alt="Stagehand" />
<img src="https://img.shields.io/badge/Browserbase-111827?style=flat-square" alt="Browserbase" />
<img src="https://img.shields.io/badge/Retell_AI-111827?style=flat-square" alt="Retell AI" />

Backend, data & infrastructure
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
<img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" />
<img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" alt="Express" />
<img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot" />
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
<img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB" />
<img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis" />
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
<img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" />
<img src="https://img.shields.io/badge/Jira-0052CC?style=flat-square&logo=jira&logoColor=white" alt="Jira" />
A peek at my GitHub activity
<details>
  <summary><b>Open contribution graph and language breakdown</b></summary>
  <br />
  <div align="center">
    <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=logicalaryan&layout=compact&theme=tokyonight&hide_border=true&bg_color=0D1117" alt="Most used languages" height="165" />
    <br /><br />
    <img src="https://github-readme-activity-graph.vercel.app/graph?username=logicalaryan&bg_color=0D1117&color=00F0FF&line=00F0FF&point=FFFFFF&area=true&hide_border=true" alt="GitHub contribution activity" width="100%" />
  </div>
</details>Let's connect
I'm open to AI/ML, RAG, backend, full-stack, and voice AI opportunities, as well as collaborations with people building useful products.
<p align="center">
  <a href="https://linkedin.com/in/justcodesaryan/">LinkedIn</a> ·
  <a href="mailto:aryanuseful@gmail.com">Email</a> ·
  <a href="https://github.com/logicalaryan">GitHub</a>
</p><div align="center">
  <i>“I like AI that can do more than generate an answer — it should retrieve, act, and prove that it works.”</i>
</div>
