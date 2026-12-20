# Delivery CRM: over R$1 million sold by AI through a fully automated sales flow

**Felipe Nóbrega — Software Engineer / Applied AI** · [Professional profile](https://www.felipenobrega.com.br/en/felipe-nobrega) · [Português](delivery-crm.pt-BR.md)

**Over R$1 million sold by AI through a 100% automated sales flow.** The production snapshot below records approximately R$1.76 million in paid/finalized AI-origin sales.

## Business context and my role

This client CRM connects conversational sales to catalog, customer and order data. The engineering challenge is to turn a request into a valid operational workflow while keeping business rules and permissions explicit.

My work spans requirements, architecture, data modeling, backend/frontend implementation, integrations, testing and production evolution through Nóbrega.dev.

## Engineering decisions

- **Ground answers in business data.** RAG with PostgreSQL/pgvector retrieves relevant information, and 19 AI tools connect the assistant to catalog and order workflows.
- **Validate actions in backend services.** Permissions, business rules and persisted workflow state govern actions. Generated text does not replace those checks.
- **Confirm and deduplicate effects.** Customer confirmation, state validation and idempotency help prevent repeated requests from producing duplicate actions.
- **Keep human review available.** A human handoff is part of the workflow when the system cannot safely complete the request.
- **Separate asynchronous work and conversational quality.** Queues, webhooks, operational visibility and evaluation scenarios address different failure modes.

This is a conceptual view of responsibilities, rather than a client deployment diagram:

```mermaid
flowchart LR
  A[Customer request] --> B[Assistant and retrieval]
  B --> C[Typed business tools]
  C --> D[Backend validation and permissions]
  D --> E[Persisted workflow and integrations]
  D --> F[Confirmation or human handoff]
  E --> G[Outcome returned to the conversation]
```

## Production evidence

Snapshot verified on **8 December 2026**:

| Measure | Observed value |
|---|---:|
| Paid/finalized sales across the CRM | Approximately R$2.01 million |
| Paid/finalized sales from the AI-origin channel | Approximately R$1.76 million |
| AI-origin orders in that snapshot | 13,273 |

Cancelled orders are excluded. These figures describe client-platform transactions, not my personal revenue. The AI sales flow is 100% automated, as confirmed by me on 20 December 2026; human handoff remains available for exceptions. The totals above are the dated transaction snapshot, not a measurement of causal sales uplift from AI.

## Runnable public reference

[LLM Workflow Reliability Demo](https://github.com/felipenobrg/llm-workflow-reliability-demo) is an independent Python/FastAPI reference with six synthetic scenarios and 26 automated tests. It makes tenant scope, typed tools, confirmation, durable idempotency and uncertain outcomes inspectable.

The reference uses fictional data and scripted proposals, with no live LLM, payment or messaging calls. It illustrates engineering concepts; it is not the client's source code, a production benchmark or a reproduction of the transaction totals above.

## What I can walk through in an interview

1. How a business request maps to a tool contract and backend validation.
2. Why confirmation and idempotency solve different problems.
3. Where retries stop and human review becomes necessary.
4. How to evaluate conversational output separately from deterministic business rules.

Client source code and customer records remain private. This case includes aggregated information and my confirmation about the automated sales flow.

[Professional background and contact](https://www.felipenobrega.com.br/en/felipe-nobrega) · [LinkedIn](https://www.linkedin.com/in/felipenobrg/)
