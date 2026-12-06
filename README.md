# ⚡ AI Code Debugger
### Find bugs. Understand code. Debug smarter.

<!-- =============== BANNER =============== -->
<p align="center">

<img width="1536" height="1024" alt="AI Code Debugger Showcase" src="https://github.com/user-attachments/assets/0185c964-44ac-438c-b0a7-838870c6f57e" />


</p>

<p align="center">
  <b>An AI-powered debugging assistant that helps developers understand errors, analyze code, and find solutions faster.</b>
</p>

<p align="center">
  <a href="https://ai-code-debugger-v2.vercel.app">🚀 Live Demo</a>
  &nbsp;•&nbsp;
  <a href="#-features">✨ Features</a>
  &nbsp;•&nbsp;
  <a href="#-how-it-works">⚙️ How It Works</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-16-black?logo=next.js" />
  <img src="https://img.shields.io/badge/AI-Google_Gemini-blue" />
  <img src="https://img.shields.io/badge/RAG-Powered-purple" />
  <img src="https://img.shields.io/badge/Deployment-Vercel-success" />
</p>

---

## 🎬 Meet Your Debugging Assistant

<!-- Add your demo GIF here -->
<!-- ![AI Code Debugger Demo](assets/demo.gif) -->

Debugging can be frustrating.

You encounter an error, search through multiple files, try random fixes, and sometimes end up creating three new bugs while fixing one.

**AI Code Debugger makes that process smarter.**

Upload your codebase, describe the issue, and let AI analyze your code to help identify potential root causes and suggest solutions.

---

## 💡 What Is AI Code Debugger?

AI Code Debugger is a web-based AI tool designed to assist developers in debugging their applications.

Instead of analyzing isolated snippets, it can work with an uploaded project, extract source files, process relevant code, and use AI to provide context-aware debugging assistance.

The project evolved from a simple ZIP-based AI debugging tool into a more advanced codebase-aware debugging experience.

---

## ✨ Features

<table>
<tr>
<td width="50%">

### 📦 Codebase Upload
Upload your project in ZIP format and get started without manually pasting files.

</td>
<td width="50%">

### 🧠 AI-Powered Analysis
Use Google's Gemini models to investigate bugs, errors, and unexpected code behavior.

</td>
</tr>

<tr>
<td width="50%">

### 🔍 Context-Aware Debugging
Analyze relevant code context instead of relying entirely on isolated error messages.

</td>
<td width="50%">

### 🧩 Semantic Code Retrieval
Use embeddings and similarity-based retrieval to identify code relevant to the debugging problem.

</td>
</tr>

<tr>
<td width="50%">

### 💬 Explain the Problem
Get explanations of possible causes in language developers can understand.

</td>
<td width="50%">

### 💡 Suggested Solutions
Receive potential fixes and recommendations to help investigate and resolve issues.

</td>
</tr>
</table>

---

## ⚙️ How It Works

```mermaid
flowchart TD
    A["📦 Upload Project ZIP"] --> B["📂 Extract Source Files"]
    B --> C["🔎 Process Codebase"]
    C --> D["🧠 Generate Embeddings"]
    D --> E["📚 Retrieve Relevant Context"]
    E --> F["🤖 AI Analysis with Gemini"]
    F --> G["🐛 Identify Potential Root Cause"]
    G --> H["💡 Explanation & Suggested Solution"]
```

### The debugging journey

**01 — Upload your project**

Upload your application as a ZIP file.

**02 — Process the code**

The application extracts and processes supported source files.

**03 — Understand the context**

Relevant code is organized and indexed to help the AI understand the project.

**04 — Investigate the bug**

Describe the issue, error, or unexpected behavior you're experiencing.

**05 — AI reasoning**

Gemini analyzes the problem alongside relevant code context.

**06 — Get insights**

Receive explanations, potential root causes, and suggested solutions.

---

## 🏗️ Technical Architecture

```mermaid
flowchart LR
    USER["👤 Developer"] --> APP["Next.js Application"]
    APP --> UPLOAD["ZIP Upload"]
    UPLOAD --> PARSER["File Extraction & Parsing"]
    PARSER --> CHUNK["Code Chunking"]
    CHUNK --> EMB["Embedding Generation"]
    EMB --> RETRIEVE["Semantic Retrieval"]
    QUERY["Debugging Query"] --> RETRIEVE
    RETRIEVE --> CONTEXT["Relevant Code Context"]
    CONTEXT --> GEMINI["Google Gemini"]
    GEMINI --> RESULT["Debugging Explanation"]
    RESULT --> APP
```

---

## 🛠️ Tech Stack

| Technology | Usage |
|---|---|
| Next.js 16 | Full-stack application |
| React | Frontend UI |
| TypeScript | Type safety |
| Google Gemini | AI reasoning |
| Google GenAI SDK | AI integration |
| Transformers.js | Embedding generation |
| MiniLM | Semantic embeddings |
| RAG | Context-aware AI analysis |
| ZIP Processing | Project extraction |
| Vercel | Deployment |

---

## 🔬 Version Evolution

### V1 — AI Code Debugger

The initial version focused on making AI debugging simple.

- Upload a ZIP codebase
- Submit a debugging question
- Analyze the project with AI
- Get potential solutions and explanations

### V2 — AI Code Debugger

The improved version introduced a more context-aware analysis pipeline.

- Improved codebase processing
- Semantic embeddings
- Code chunking
- Context retrieval
- RAG-based debugging
- Improved analysis workflow
- Better handling of larger projects

> The goal of V2 was to move beyond simply sending code to an AI and build a debugging workflow that retrieves more relevant context before generating its response.

---

## 📸 Project Preview

<!-- Replace these placeholders with screenshots -->

### Dashboard

<!-- ![Dashboard](assets/dashboard.png) -->

### Upload & Analysis

<!-- ![Analysis](assets/analysis.png) -->

### AI Debugging Results

<!-- ![Results](assets/results.png) -->

---

## 🎯 Who Is It For?

- Developers troubleshooting bugs
- Beginners learning unfamiliar code
- Engineers working with existing codebases
- Developers investigating errors across multiple files
- Anyone who wants a second opinion while debugging

---

## 🧩 Engineering Challenges

**Managing codebase context**

Large projects contain more code than can practically be passed into one AI request. Retrieving relevant sections helps improve efficiency and relevance.

**Improving retrieval quality**

Semantic search helps locate code related to the meaning of a debugging query, rather than relying exclusively on exact keyword matches.

**Handling uploaded projects**

ZIP processing requires file validation, extraction limits, and controlled processing to prevent oversized or unsupported projects from overwhelming the application.

**AI reliability**

AI-generated solutions can be incorrect. The tool is designed to assist debugging, not replace developer review, testing, or judgment.

---

## 🗺️ Roadmap

- [ ] Better dependency and file relationship analysis
- [ ] Stack trace understanding
- [ ] Interactive debugging conversations
- [ ] AI-generated patch previews
- [ ] Code quality analysis
- [ ] Expanded language support
- [ ] Improved context retrieval

---

## 🚀 Try It

<p align="center">

### Stop guessing. Start debugging smarter.

<a href="https://ai-code-debugger-v2.vercel.app">
  <b>⚡ Launch AI Code Debugger</b>
</a>

</p>

---

<p align="center">
  Built with curiosity, code, and AI. ❤️
</p>
