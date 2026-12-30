# Customer-Facing AI Agent Platform

**Enterprise AI Architecture | AWS | Amazon EKS | Agentic AI**

An enterprise AI architecture illustrating a customer-facing conversational platform, integrating customer interaction channels, agent orchestration, enterprise systems and a scalable custom agent platform.

## Architecture

<img width="2562" height="1412" alt="customer_facing_ai_agent_architecture-01 - Enterprise Architecture drawio" src="https://github.com/user-attachments/assets/5668e79e-d429-4330-936c-3b2381426e6b" />


## Key Components

- **Customer Interaction:** Web application and Amazon Connect for customer conversations.
- **Authentication:** Okta integration using OAuth 2.0 / OIDC.
- **Conversation Processing:** API Gateway, AWS Lambda, SNS and SQS for session management and event processing.
- **Agent Platform:** Custom agent control plane hosted on Amazon EKS.
- **AI Security:** Prompt injection and adversarial attack detection with security evaluation.
- **Context & Memory:** Context management and persistent memory using PostgreSQL.
- **Multi-Agent Orchestration:** Agent workflows, coordination and delegation.
- **Enterprise Integrations:** MCP-based enterprise tool integrations.
- **LLM Access:** Independently hosted LiteLLM gateway with general-purpose model provider routing.
- **Observability:** LangSmith tracing and contact ID correlation.
- **Data Synchronization:** Lambda and DynamoDB for customer profile, session and account data.

## Architecture Highlights

- Separation of customer-facing conversation handling and agent execution.
- Centralized model access through LiteLLM.
- Dedicated AI security and context management capabilities.
- Multi-agent orchestration with enterprise tool integrations.
- Event-driven conversation processing.
- Independently hosted and extensible agent platform.

## Technology Stack

AWS | Amazon EKS | Amazon API Gateway | AWS Lambda | Amazon Connect | SNS | SQS | DynamoDB | LiteLLM | LangSmith | PostgreSQL | MCP

## Architecture Metrics

The architecture diagram documents the following production outcomes:

- 20K monthly visits
- 92% conversation containment
- 4.2/5 CSAT

## Implementation Notes

The internal ALB ingress is identified as a proposed component and remains subject to deployment verification.

---

**Architecture documentation:** Editable Draw.io source and visual architecture reference.
