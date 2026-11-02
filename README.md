<div align="center">

<h1>Yash Bisht</h1>

<p><strong>Full-Stack Engineer</strong> · SaaS products · Applied AI</p>

<p>I build products end to end: interfaces, APIs, data models, billing, and AI workflows that work together.</p>

<p>
  <a href="https://linkedin.com/in/yashbisht26"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&amp;logo=linkedin&amp;logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:yashbisht2005@gmail.com"><img src="https://img.shields.io/badge/Email-24292F?style=for-the-badge&amp;logo=gmail&amp;logoColor=white" alt="Email" /></a>
  <a href="https://github.com/itsyashbisht"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="GitHub" /></a>
</p>

</div>

---

## Building now

- **Kumba AI** — Developing customer and admin portal features across organisation activation, customer operations, billing, and AI-assisted content creation. My work spans Next.js interfaces, backend workflows, data access, and Stripe integrations.
- **YallaMashoor** — Building a MENA-focused product discovery platform with Next.js, Cloudflare Workers, D1, Drizzle, and Clerk. The product includes submission and publishing flows, Stripe checkout, and moderated AI-generated reactions. *In development.*

## Selected work

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>IntelliVault</h3>
      <p>Workspace-scoped document intelligence with ingestion, hybrid retrieval, cited streaming answers, evaluation, role-based access, and SaaS billing.</p>
      <p><strong>Stack:</strong> Next.js · TypeScript · PostgreSQL/pgvector · Drizzle · Clerk · Stripe</p>
      <p><a href="https://github.com/itsyashbisht/IntelliVault-Enterprise">Explore the code →</a></p>
    </td>
    <td width="50%" valign="top">
      <h3>NestIQ</h3>
      <p>Hotel discovery and booking platform with natural-language search, streaming property chat, and a custom tool-calling concierge that checks availability and calculates prices before checkout.</p>
      <p><strong>Stack:</strong> Next.js · Express · MongoDB · Groq · Razorpay</p>
      <p><a href="https://github.com/itsyashbisht/nestIQ-client">Frontend</a> · <a href="https://github.com/itsyashbisht/nestIQ-server">Backend and agent loop →</a></p>
    </td>
  </tr>
</table>

## Systems behind the features

| Concern | How I've handled it |
| --- | --- |
| **Tenant isolation** | Workspace-scoped data access and API-layer role checks in IntelliVault. |
| **Retrieval quality** | pgvector and PostgreSQL full-text search, fused with reciprocal rank fusion and reranked before answer generation. |
| **Agent control** | A hand-rolled tool loop in NestIQ; database queries determine availability and prices, while the model handles conversation and tool selection. |
| **Billing integrity** | Server-side usage limits and Stripe webhook verification in IntelliVault; Razorpay signature verification in NestIQ. |

```text
IntelliVault  document → parse/chunk → embed/index → hybrid search → rerank → cited answer → evaluation
NestIQ       request → model → tool call → database check → response → booking checkout
```

## Core stack

- **Frontend:** React, Next.js, TypeScript, Tailwind CSS
- **Backend:** Node.js, Express, Next.js Route Handlers, Cloudflare Workers
- **Data:** PostgreSQL, pgvector, Drizzle ORM, MongoDB, Cloudflare D1
- **AI:** RAG, tool calling, streaming; OpenAI, Gemini, Groq, AWS Bedrock
- **Product integrations:** Clerk, Stripe, Razorpay

---

Previously, I worked on an Electron and React desktop application at **SoftworkerAI**. I'm interested in full-stack and AI engineering roles with product teams building useful software at scale.
