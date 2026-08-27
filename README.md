# Privaro + n8n

![n8n](https://img.shields.io/badge/n8n-compatible-red)
![license](https://img.shields.io/badge/license-MIT-green)

**Build AI automations in n8n — without exposing sensitive data.**

---

## 🚀 What this is

This example shows how to insert **Privaro** into an n8n workflow using plain
**HTTP Request** nodes — no community package required, works on any n8n
instance (Cloud or self-hosted).

👉 Before data reaches OpenAI, it is sanitized. After the response comes
back, real values are restored inside the same workflow.

---

## 🧩 Architecture

```
Manual Trigger → Sample Input → Privaro (Protect) → OpenAI (Chat) → Privaro (Detokenize)
```

---

## ⚡ Quickstart

1. Download [`workflow.json`](./workflow.json) from this repo.
2. In n8n: **Workflows → Import from File** → select `workflow.json`.
3. Set these environment variables on your n8n instance (**Settings →
   Environments**, or your hosting platform's env var config):

   | Variable | Where to get it |
   |---|---|
   | `PRIVARO_API_KEY` | Privaro dashboard → Admin → API Keys (format `prvr_...`, sent as `X-Privaro-Key`) |
   | `PRIVARO_PIPELINE_ID` | Privaro dashboard → Pipelines → click a pipeline → copy its UUID |
   | `OPENAI_API_KEY` | <https://platform.openai.com/api-keys> |
   | `PRIVARO_BASE_URL` | Optional — defaults to `https://api.privaro.ai`, only override for self-hosted/VPC deployments |
   | `OPENAI_MODEL` | Optional — defaults to `gpt-4o-mini` |

4. Open the **Sample Input** node and replace the example text with your own
   trigger data (a webhook, a form, an email — whatever starts your real
   workflow).
5. Run it manually (▶ button) to see PII get tokenized before OpenAI ever
   sees it, and restored again in the final node's output.

> **Verification note:** this JSON was hand-built against n8n's HTTP Request
> node schema and validated as syntactically correct JSON, but wasn't run
> against a live n8n instance before publishing (none was available in the
> environment that generated it). If it doesn't import cleanly for your n8n
> version, please open an issue — and in the meantime, the community node's
> own repo has a working, actively-used example workflow:
> [`n8n-nodes-privaro/examples/support-triage.json`](https://github.com/Maperez1972/n8n-nodes-privaro/blob/main/examples/support-triage.json),
> which uses the installable Privaro community node instead of raw HTTP
> Request calls (see that repo's README for install instructions).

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
- Community n8n node (installable) → https://github.com/Maperez1972/n8n-nodes-privaro
- LangChain example → https://github.com/Maperez1972/privaro-langchain-example
- CrewAI example → https://github.com/Maperez1972/privaro-crewai-example

---

## 🧭 Final Thought

Automation connects systems.

Privaro protects what flows between them.
