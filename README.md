# 📝 Blog Writing Agent

> An AI-powered multi-agent blog generation system built using LangGraph, LLMs, Web Research, and Automated Image Generation. The agent plans, researches, writes, and enriches blog posts with diagrams, producing publication-ready Markdown articles with minimal human intervention.

---

## 🚀 Overview

Writing high-quality technical blogs requires multiple stages:

- Understanding the topic
- Researching recent information
- Structuring content
- Writing coherent sections
- Creating visual explanations
- Combining everything into a polished article

Instead of relying on a single LLM prompt, this project uses a multi-agent architecture where specialized AI agents collaborate to produce better blogs.

The system automatically decides whether research is needed, gathers evidence, creates a writing plan, generates sections in parallel, adds technical diagrams, and exports a complete blog.

---

## ✨ Features

### 🧠 Intelligent Topic Routing

Determines whether the topic requires:

#### Closed Book Mode
- Evergreen concepts
- No external research needed

#### Hybrid Mode
- Mix of existing knowledge and recent information

#### Open Book Mode
- Current events
- Latest AI models
- Industry news
- Research papers

---

### 🔍 Automated Research

Uses Tavily Search to:

- Search relevant sources
- Collect evidence
- Filter outdated information
- Build structured knowledge for blog generation

---

### 📋 Blog Planning Agent

Creates:

- Blog title
- Audience profile
- Writing tone
- Section breakdown
- Word targets
- Writing constraints

---

### ⚡ Parallel Content Generation

Each section is assigned to a dedicated worker agent.

Benefits:

- Faster generation
- Better section specialization
- Reduced context overload
- More scalable architecture

---

### 🎨 AI Image Generation

The system automatically decides:

- Whether diagrams are necessary
- Where visuals should be inserted
- What image prompts should be generated

Generated visuals are then embedded directly into the final blog.

---

### 📄 Markdown Export

Produces:

- Clean Markdown files
- Embedded images
- Downloadable bundles
- Publication-ready content

---

## 🏗️ Architecture

### Multi-Agent Workflow

```text
START
  │
  ▼
ROUTER
  │
  ├────► RESEARCH (if needed)
  │
  ▼
ORCHESTRATOR
  │
  ▼
WORKERS (Parallel Section Writers)
  │
  ▼
REDUCER
  │
  ├── Merge Content
  ├── Decide Images
  └── Generate Images
  │
  ▼
END
```

### Agent Flow

```mermaid
flowchart TD

A([Start])

B[Router]
C[Research]
D[Orchestrator]

E[Worker Agents]

F[Merge Content]
G[Decide Images]
H[Generate Images]

I([End])

A --> B
B -->|Needs Research| C
B -->|No Research| D
C --> D
D --> E
E --> F
F --> G
G --> H
H --> I
```

---

## 🧩 Agent Responsibilities

### Router Agent

The first decision-maker.

Responsibilities:

- Analyze topic
- Determine blog mode
- Create research queries
- Define recency requirements

---

### Research Agent

Collects external knowledge.

Responsibilities:

- Search the web
- Extract evidence
- Filter irrelevant sources
- Prepare structured knowledge

---

### Orchestrator Agent

Acts as the project manager.

Responsibilities:

- Create blog outline
- Define sections
- Assign tasks
- Set writing constraints

---

### Worker Agents

Content specialists.

Responsibilities:

- Write assigned sections
- Use evidence when required
- Generate code snippets
- Maintain writing quality

---

### Reducer Agent

Final content assembler.

Responsibilities:

- Merge sections
- Improve coherence
- Decide visual requirements
- Generate diagrams
- Produce final Markdown

---

## 🖥️ Frontend

Built with Streamlit.

Features include:

- Blog topic input
- Real-time workflow monitoring
- Evidence visualization
- Markdown preview
- Image preview
- Download generated blogs
- View previously generated blogs

---

## 🛠️ Tech Stack

### AI & Agents

- LangGraph
- LangChain
- OpenRouter
- OpenAI Compatible APIs
- Gemini Image Generation

### Research

- Tavily Search API

### Frontend

- Streamlit

### Backend

- Python

### Data Handling

- Pydantic
- Pandas

---

## 📂 Project Structure

```text
Blog-Writing-Agent/
│
├── final_BWA_backend.py
├── final_frontend.py
│
├── images/
│   ├── image1.png
│   ├── image2.png
│   └── ...
│
├── generated_blog.md
├── requirements.txt
├── .env
└── README.md
```

---

## ⚙️ Environment Variables

Create a `.env` file:

```env
OPENROUTER_API_KEY=your_openrouter_key

TAVILY_API_KEY=your_tavily_key

GOOGLE_API_KEY=your_google_api_key
```

---

## ▶️ Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/blog-writing-agent.git

cd blog-writing-agent
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the application:

```bash
streamlit run final_frontend.py
```

---

## 📸 Example Use Cases

### Technical Blogs

- LangGraph Tutorial
- RAG Architecture
- LLM Agents
- Machine Learning Pipelines

### Industry Articles

- Weekly AI News
- New Model Releases
- Research Summaries

### Educational Content

- System Design
- Deep Learning Concepts
- Software Engineering Guides

---

## 💡 Core Idea Behind The Project

Most AI writing tools attempt to perform planning, research, writing, editing, and formatting within a single prompt.

This project explores a different approach:

> Break a complex creative task into specialized agents and let each agent focus on one responsibility.

The architecture mirrors a real editorial team:

**Editor → Researcher → Planner → Writers → Designer → Publisher**

Each agent contributes independently, resulting in:

- Better content structure
- Improved factual grounding
- More scalable workflows
- Easier future enhancements
- Cleaner separation of responsibilities

By combining agent orchestration, web research, parallel writing, and automated visual generation, the system creates high-quality technical blogs with minimal human effort.

---

## 🔮 Future Improvements

- Human-in-the-loop editing
- SEO optimization agent
- Citation verification agent
- Multi-language blog generation
- WordPress publishing integration
- PDF export support
- Social media post generation
- Vector database memory

---

## 👨‍💻 Author

**Amrit**

B.Tech Mechanical & Automation Engineering  
Indian Institute of Information Technology Bhagalpur (IIIT Bhagalpur)

### Interests

- Generative AI
- Multi-Agent Systems
- LangGraph Workflows
- LLM Applications
- AI Automation

---

⭐ If you found this project interesting, consider giving the repository a star.