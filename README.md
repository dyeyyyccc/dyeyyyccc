<!-- Header -->
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:161b22,100:1f6feb&height=140&section=header&text=John%20Carl%20Santos&fontSize=40&fontColor=ffffff&fontAlignY=55&desc=Aspiring%20Product%20Engineer%20%C2%B7%20Agents%20%26%20SDKs%20%C2%B7%20Philippines%20%F0%9F%87%B5%F0%9F%87%AD&descAlignY=75&descSize=14&descColor=8b949e" width="100%"/>
</div>

<br/>

<!-- Intro -->
<p align="left">
  <code>// <a href="https://www.dyeyc.dev/">dyeyc.dev</a></code>
</p>

### Hey, I'm CJ 👋


<p align="left">
  <img src="https://komarev.com/ghpvc/?username=dyeyyyccc&label=Profile%20views&color=0e75b6&style=flat" />
</p>

Full-stack AI engineer intern at Ed3n Ventures and 4th-year CS student at PCU Bulacan, class of 2027.

I build products end to end, with agents and SDKs inside: the app, the agent, the MCP server that puts it in your AI client, and the evals that show it works. My rule is that a 200 is not proof. Every project below ends in a measured result, not "it runs".

```ts
const status = {
  location: "Philippines 🇵🇭",
  building: "Resumae — resume checks and a job tracker, inside your AI client",
  certs: ["Oracle GenAI", "AWS"],
  openTo: "product engineer / founding engineer roles, 2027",
};
```

<br/>

---

## 🚀 Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>📄 <a href="https://resumae.tech">Resumae</a></h3>
      <p>Check your resume against a real job post, fix the gaps in the same workspace, and track every application. A tailoring agent picks your best resume and proposes edits you approve; nothing is rewritten silently. Use it from Claude, ChatGPT or Cursor over MCP, or forward a recruiter's email and the tracker updates itself.</p>
      <p>
        <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white"/>
        <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white"/>
        <img src="https://img.shields.io/badge/AI_SDK-000000?style=flat-square&logo=vercel&logoColor=white"/>
        <img src="https://img.shields.io/badge/MCP-000000?style=flat-square&logo=modelcontextprotocol&logoColor=white"/>
        <img src="https://img.shields.io/badge/Clerk-6C47FF?style=flat-square&logo=clerk&logoColor=white"/>
      </p>
      <sub>live at resumae.tech · remote MCP server with OAuth · evals flag facts the agent invented</sub>
      <sub>Live product. The source is private. A short write-up of the architecture, the MCP server, and the evals is coming.</sub>
    </td>
    <td width="50%" valign="top">
      <h3>🛎️ <a href="https://github.com/dyeyyyccc/relaydesk">relaydesk</a></h3>
      <p>AI customer support as a widget plus a staff inbox. It answers from the business's help center with citations, and when the help center has no answer it says so and opens a ticket. A co-pilot drafts the reply; a person sends it. One help center per business, self-serve setup, and an MCP server so agents can work the inbox.</p>
      <p>
        <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white"/>
        <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white"/>
        <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white"/>
        <img src="https://img.shields.io/badge/Langfuse-0A0A0A?style=flat-square"/>
        <img src="https://img.shields.io/badge/MCP-000000?style=flat-square&logo=modelcontextprotocol&logoColor=white"/>
      </p>
      <sub>retrieval hit@3 55/60 · ticket precision 1.00 · Langfuse experiment gate on every PR</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>✍️ <a href="https://github.com/dyeyyyccc/auto-learn">auto-learn</a></h3>
      <p>Fix your sentence, and learn the word that fixed it. An ESL writing tool where the better word is withheld server-side until you open its card: the replacement text does not exist on the client until the teaching does. Now with a speaking partner.</p>
      <p>
        <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white"/>
        <img src="https://img.shields.io/badge/Hono-E36002?style=flat-square&logo=hono&logoColor=white"/>
        <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white"/>
        <img src="https://img.shields.io/badge/Zod-3E67B1?style=flat-square&logo=zod&logoColor=white"/>
      </p>
      <sub>pnpm monorepo · shared Zod contract · evals · Playwright e2e</sub>
    </td>
    <td width="50%" valign="top">
      <h3>📉 <a href="https://github.com/dyeyyyccc/rag-eval-harness">rag-eval-harness</a></h3>
      <p>Your RAG got worse. Your tests stayed green. A regression gate for RAG pipelines: score a golden set, keep every run, and fail CI when retrieval or answers slip. A weaker retriever cut <b>context recall 0.880 → 0.740</b> and the gate exited 1.</p>
      <p>
        <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
        <img src="https://img.shields.io/badge/RAGAS-1C3C3C?style=flat-square"/>
        <img src="https://img.shields.io/badge/PyPI-3775A9?style=flat-square&logo=pypi&logoColor=white"/>
      </p>
      <sub>on PyPI · keyless CI mode · baseline diff view</sub>
    </td>
  </tr>
</table>

<br/>

---

## 🌍 Open Source

I fix bugs in the AI tools I build on. Merged pull requests, counted live:

| Project | What it is | Merged |
| --- | --- | :---: |
| [kyegomez/swarms](https://github.com/kyegomez/swarms/pulls?q=is%3Apr+author%3Adyeyyyccc+is%3Amerged) | Multi-agent orchestration framework | ![merged](https://img.shields.io/github/issues-search?query=repo%3Akyegomez%2Fswarms%20author%3Adyeyyyccc%20is%3Apr%20is%3Amerged&label=merged&color=2ea44f) |
| [Asymptote-Labs/agent-beacon](https://github.com/Asymptote-Labs/agent-beacon/pulls?q=is%3Apr+author%3Adyeyyyccc+is%3Amerged) | Memory layer for AI agents | ![merged](https://img.shields.io/github/issues-search?query=repo%3AAsymptote-Labs%2Fagent-beacon%20author%3Adyeyyyccc%20is%3Apr%20is%3Amerged&label=merged&color=2ea44f) |
| [mcp-use/mcp-use](https://github.com/mcp-use/mcp-use/pulls?q=is%3Apr+author%3Adyeyyyccc+is%3Amerged) | Full-stack framework for MCP servers, clients and agents | ![merged](https://img.shields.io/github/issues-search?query=repo%3Amcp-use%2Fmcp-use%20author%3Adyeyyyccc%20is%3Apr%20is%3Amerged&label=merged&color=2ea44f) |
| [hydra-db/selfgraph](https://github.com/hydra-db/selfgraph/pulls?q=is%3Apr+author%3Adyeyyyccc+is%3Amerged) | Versioned knowledge graphs for AI agents | ![merged](https://img.shields.io/github/issues-search?query=repo%3Ahydra-db%2Fselfgraph%20author%3Adyeyyyccc%20is%3Apr%20is%3Amerged&label=merged&color=2ea44f) |
| [traceroot-ai](https://github.com/pulls?q=is%3Apr+author%3Adyeyyyccc+org%3Atraceroot-ai+is%3Amerged) | Open-source observability and debugging for AI agents | ![merged](https://img.shields.io/github/issues-search?query=org%3Atraceroot-ai%20author%3Adyeyyyccc%20is%3Apr%20is%3Amerged&label=merged&color=2ea44f) |

<br/>

---

## 🛠️ Tech Stack

**Product**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-3E67B1?style=flat-square&logo=zod&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Drizzle](https://img.shields.io/badge/Drizzle-C5F74F?style=flat-square&logo=drizzle&logoColor=black)
![Inngest](https://img.shields.io/badge/Inngest-000000?style=flat-square)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

<sub>In <a href="https://github.com/dyeyyyccc/relaydesk">relaydesk</a>, <a href="https://github.com/dyeyyyccc/pos">pos</a>, <a href="https://github.com/dyeyyyccc/dolphub">dolphub</a> and <a href="https://github.com/dyeyyyccc/auto-learn">auto-learn</a>.</sub>

**AI: agents, tools and evals**

![MCP](https://img.shields.io/badge/MCP-000000?style=flat-square&logo=modelcontextprotocol&logoColor=white)
![Vercel AI SDK](https://img.shields.io/badge/AI_SDK-000000?style=flat-square&logo=vercel&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=claude&logoColor=white)
![Evals](https://img.shields.io/badge/Evals-1C3C3C?style=flat-square)
![Langfuse](https://img.shields.io/badge/Langfuse-0A0A0A?style=flat-square)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-425CC7?style=flat-square&logo=opentelemetry&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white)

<sub>An MCP server, a Langfuse eval gate on every PR and OpenTelemetry tracing in <a href="https://github.com/dyeyyyccc/relaydesk">relaydesk</a>; the AI SDK in <a href="https://github.com/dyeyyyccc/auto-learn">auto-learn</a> and <a href="https://github.com/dyeyyyccc/agentmail-setup-bench">agentmail-setup-bench</a>.</sub>

**Also**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Ragas](https://img.shields.io/badge/Ragas-1C3C3C?style=flat-square)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

<sub>Python for evals in <a href="https://github.com/dyeyyyccc/rag-eval-harness">rag-eval-harness</a>; Go and SQLite in <a href="https://github.com/dyeyyyccc/tracelet">tracelet</a>.</sub>

<br/>

---

## 📊 GitHub Stats

<div align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=dyeyyyccc&theme=github-dark-blue&hide_border=true&background=0d1117&stroke=30363d&ring=58a6ff&fire=58a6ff&currStreakLabel=58a6ff" width="540" />
</div>

<br/>

---

<!-- Footer -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:161b22,100:1f6feb&height=120&section=footer" width="100%"/>
