# Privaro + n8n

![n8n](https://img.shields.io/badge/n8n-compatible-red)
![license](https://img.shields.io/badge/license-MIT-green)

**Build AI automations in n8n — without exposing sensitive data.**

---

## 🚀 What this is

This example shows how to insert **Privaro** into an n8n workflow.

👉 Before data reaches OpenAI, it is sanitized.

---

## 🧩 Architecture

```
Trigger → Privaro → OpenAI → Output
```

---

## 🔥 Why this matters

Automation tools:

- connect systems
- process sensitive data
- lack governance

👉 Privaro adds:

- data minimization
- safe LLM usage
- traceability

---

## ❌ Without Privaro

- Raw data sent to LLM
- Data leakage risk
- No audit

## ✅ With Privaro

- Tokenized inputs
- Controlled flows
- Enterprise-ready

---

## ⚡ Quickstart

1. Import workflow JSON into n8n  
2. Configure env variables  
3. Run

---

## 🤖 Use cases

- Email automation
- CRM workflows
- Document processing

---

## 🧠 Who is this for

- Automation engineers
- Ops teams
- AI builders

---

## 🔗 Related

- Proxy → https://github.com/Maperez1972/privaro-proxy
- LangChain example
- CrewAI example

---

## 🧭 Final Thought

Automation connects systems.

Privaro protects what flows between them.
