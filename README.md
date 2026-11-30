# ⚡ CodeFix AI
### Understand the bug. Fix the code. Ship with confidence.

<!-- ===================== BANNER ===================== -->
<p align="center">
  <img width="1536" height="1024" alt="AI Code Debugger Showcase" src="https://github.com/user-attachments/assets/97c70eb3-9ed7-475e-a743-77eee46bf166" />
</p>

<p align="center">
  <b>AI-powered codebase debugging that understands your project, not just your error message.</b>
</p>

<p align="center">
  <a href="https://ai-code-debugger-v2.vercel.app">
    🚀 Live Demo
  </a>
  &nbsp;•&nbsp;
  <a href="#-how-it-works">
    ⚙️ How It Works
  </a>
  &nbsp;•&nbsp;
  <a href="#-features">
    ✨ Features
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-16-black?logo=next.js" />
  <img src="https://img.shields.io/badge/AI-Gemini-blue?logo=google" />
  <img src="https://img.shields.io/badge/RAG-Enabled-purple" />
  <img src="https://img.shields.io/badge/Status-Live-success" />
</p>

---

<!-- ===================== DEMO PREVIEW ===================== -->
## 🎬 See CodeFix AI in Action

<!-- Replace with your demo GIF -->
<!-- <p align="center"><img src="assets/demo.gif" width="100%" /></p> -->

> 🧑‍💻 Upload your codebase.  
> 🔍 Let AI understand the context.  
> 🐛 Find the problem.  
> 💡 Get actionable solutions.

Debugging shouldn't feel like searching for a needle in an entire codebase.

CodeFix AI transforms code debugging into a context-aware experience by combining codebase analysis, semantic search, and AI reasoning.

---

## 🤔 The Problem

Traditional AI coding assistants often lack the complete context of your project.

You paste an error.  
You paste a file.  
You explain your architecture.  
You repeat yourself.

**What if your AI could understand your codebase before you even ask the question?**

That's the idea behind CodeFix AI.

---

## ✨ Features

<table>
<tr>
<td width="50%">

### 📦 Codebase Upload
Upload your project as a ZIP file and let CodeFix AI analyze its structure and source files.

</td>
<td width="50%">

### 🧠 Context-Aware AI
Uses semantic embeddings and retrieval to provide relevant code context to the AI.

</td>
</tr>

<tr>
<td width="50%">

### 🐛 Intelligent Debugging
Analyze bugs, errors, unexpected behavior, and potential issues with project-aware context.

</td>
<td width="50%">

### 💡 Actionable Explanations
Receive understandable explanations, possible root causes, and suggested fixes.

</td>
</tr>

<tr>
<td width="50%">

### 🔎 Semantic Code Search
Retrieve relevant code chunks based on meaning rather than relying only on exact keyword matches.

</td>
<td width="50%">

### ⚡ Simple Workflow
From uploading your codebase to receiving debugging insights—all through a clean interface.

</td>
</tr>
</table>

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Next.js 16 | Application framework |
| React | User interface |
| TypeScript | Type-safe development |
| Google Gemini | AI-powered reasoning and analysis |
| `@google/genai` | Gemini integration |
| Transformers.js | Local embedding generation |
| `all-MiniLM-L6-v2` | Semantic code embeddings |
| RAG | Context retrieval and augmentation |
| ZIP processing | Codebase extraction and parsing |
| Vercel | Deployment and hosting |

---

## 🧠 How It Works

CodeFix AI follows a codebase-aware retrieval workflow.

```mermaid
flowchart TD
    A["📦 Upload ZIP Codebase"] --> B["📂 Extract & Parse Files"]
    B --> C["✂️ Split Code into Chunks"]
    C --> D["🧠 Generate Embeddings"]
    D --> E["🔍 Retrieve Relevant Context"]
    E --> F["🤖 Gemini AI Analysis"]
    F --> G["🐛 Identify Potential Issues"]
    G --> H["💡 Explanation & Suggested Fix"]
```

### The workflow

**01 — Upload**

Upload your project as a ZIP file.

**02 — Understand**

The application extracts and processes supported project files.

**03 — Index**

Source code is divided into smaller chunks and converted into semantic embeddings.

**04 — Retrieve**

Relevant code context is selected based on the debugging query.

**05 — Analyze**

Gemini receives the problem alongside the retrieved code context.

**06 — Resolve**

Get AI-generated debugging insights, explanations, and potential solutions.

---

## 🏗️ Architecture

CodeFix AI combines retrieval-based context with generative AI.

```mermaid
flowchart LR
    U["👤 User"] --> UI["Next.js Interface"]
    UI --> UP["ZIP Upload & Parser"]
    UP --> CH["Code Chunking"]
    CH --> EM["Embedding Model"]
    EM --> DB["Vector Representations"]
    Q["Debugging Query"] --> RET["Context Retrieval"]
    DB --> RET
    RET --> PROMPT["Context-Aware Prompt"]
    PROMPT --> AI["Gemini AI"]
    AI --> RES["Debugging Insights"]
    RES --> UI
```

### Why RAG?

Instead of sending an entire codebase blindly to an AI model, retrieval helps identify the code sections most relevant to the current problem.

This helps:

- Reduce irrelevant context
- Improve the relevance of AI responses
- Work with larger codebases more efficiently
- Ground debugging explanations in actual project files

---

## 🚀 Getting Started

Want to try it?

### 🌐 Live Application

**[Launch CodeFix AI →](https://ai-code-debugger-v2.vercel.app)**

### 🖥️ Local Setup

```bash
git clone YOUR_REPOSITORY_URL
cd ai-code-debugger
npm install
npm run dev
```

Open:

```text
http://localhost:3000
```

### Environment Variables

Create a `.env.local` file:

```env
GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL=your_supported_gemini_model
```

> 🔐 Keep your API keys private. Never commit credentials to GitHub.

---

## 📸 Screenshots

<!-- Add screenshots here when ready -->

<!--
### Dashboard
![Dashboard](assets/dashboard.png)

### Code Analysis
![Analysis](assets/analysis.png)

### Debugging Results
![Results](assets/results.png)
-->

---

## 🎯 Designed For

- Developers debugging unfamiliar codebases
- Students learning how real projects work
- Engineers investigating unexpected behavior
- Developers looking for faster root-cause analysis
- Anyone tired of explaining their entire project to an AI

---

## 🔬 Engineering Challenges

### Context Management

Large codebases cannot always be passed directly to an AI model. The application uses chunking and semantic retrieval to select relevant context.

### Semantic Retrieval

Embedding-based retrieval helps identify related code even when the user's query doesn't contain the exact variable or function name.

### AI Reliability

AI-generated debugging suggestions are not guaranteed to be correct. CodeFix AI helps investigate and understand potential problems, but suggested changes should always be reviewed and tested.

### File Processing

Uploaded codebases require controlled extraction and processing to avoid excessive resource consumption.

---

## 📈 Project Highlights

- Codebase-aware AI debugging
- Retrieval-Augmented Generation (RAG)
- Semantic search with embeddings
- ZIP-based project analysis
- Gemini-powered reasoning
- Full-stack AI application
- Deployed and accessible as a live web application

---

## 🗺️ Roadmap

- [ ] Multi-file dependency awareness
- [ ] Better error trace analysis
- [ ] Interactive code explanations
- [ ] AI-generated patch previews
- [ ] Improved retrieval ranking
- [ ] Support for additional programming languages
- [ ] More advanced code quality insights

---

## 💭 The Idea Behind CodeFix AI

> The best debugging assistant isn't the one that generates the fastest answer.
>
> It's the one that understands **why your code behaves the way it does.**

CodeFix AI is an experiment in making AI debugging more context-aware, useful, and developer-friendly.

---

<p align="center">
  <b>Built for developers. Powered by AI. Made for better debugging. ⚡</b>
</p>

<p align="center">
  <a href="https://ai-code-debugger-v2.vercel.app">Try CodeFix AI</a>
</p>
