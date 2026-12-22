# 🤖 Agentic AI Customer Support Agent
### Building Reliable AI Agents with LangChain, LangGraph & Langfuse

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![LangChain](https://img.shields.io/badge/LangChain-Agent%20Framework-green)
![LangGraph](https://img.shields.io/badge/LangGraph-Workflow%20Orchestration-orange)
![Langfuse](https://img.shields.io/badge/Langfuse-Observability-purple)
![AI](https://img.shields.io/badge/Generative%20AI-Agentic%20AI-blueviolet)

## 📌 Project Overview

This project demonstrates an **Agentic AI-based Customer Support Assistant** designed to automate customer queries related to order status, shipment tracking, and delivery information.

An e-commerce company receives hundreds of customer questions about orders, delayed shipments, delivery dates, and refunds. Answering these queries requires retrieving accurate information from multiple systems.

The solution uses an LLM-powered agent to understand customer requests, select appropriate tools, retrieve information, validate results, and generate reliable responses.

The project also focuses on an important aspect of Agentic AI engineering: **Reliability, Observability, Evaluation, and Performance Optimization.**

This is an independent hands-on project using simulated order and shipment data.

## 🎯 Business Problem

Consider a customer asking:

> "My order ORD-1042 has not arrived. Can you check the delivery status and tell me when it will arrive?"

The AI agent should:

1. Understand the customer's intent.
2. Invoke the order lookup tool.
3. Invoke the shipment tracking tool.
4. Validate the information returned by the tools.
5. Generate a response using verified information.
6. Escalate to human support if tools fail or intervention is required.

## 🏗️ Solution Architecture

The solution follows an agentic workflow using LangChain and LangGraph.

```mermaid
flowchart TD
    A[Customer Query] --> B[LLM Powered Agent]
    B --> C[LangChain Tool Selection]
    C --> D[LangGraph Workflow]
    D --> E[Order Lookup Tool]
    D --> F[Shipment Tracking Tool]
    E --> G[Response Validation]
    F --> G
    G --> H{Valid Response?}
    H -->|Yes| I[Generate Customer Response]
    H -->|No| J[Retry / Human Escalation]
    J --> K[Safe Fallback Response]
    I --> L[Langfuse Observability]
    K --> L
```

### Architecture Components

| Component | Responsibility |
|---|---|
| Customer Interface | Accepts customer queries |
| LLM-powered Agent | Understands intent and selects tools |
| LangChain | Agent and tool integration |
| LangGraph | Workflow orchestration and state management |
| Order Lookup Tool | Retrieves order information |
| Shipment Tracking Tool | Retrieves shipment information |
| Validation Layer | Validates tool responses |
| Retry Mechanism | Handles temporary tool failures |
| Human Escalation | Handles unresolved requests |
| Langfuse | Traces agent execution and performance |

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core development |
| Anthropic Claude / LLM | Natural language understanding and response generation |
| LangChain | Agent development and tool calling |
| LangGraph | Agent workflow orchestration |
| Langfuse | LLM observability and tracing |
| Promptfoo | Agent evaluation and testing |
| Simulated Database | Order and shipment information |

## 📊 Sample Dataset

The project uses simulated order and shipment records so that the application can be explored without access to real company systems.

| Order ID | Order Status | Shipment Status | Expected Delivery |
|---|---|---|---|
| ORD-1042 | Shipped | In Transit | 24 Oct |
| ORD-1043 | Delivered | Delivered | 20 Oct |
| ORD-1044 | Shipped | Tracking Unavailable | Unknown |

## 💬 Example Interaction

**Customer:**
My order ORD-1042 has not arrived. Can you check the delivery status?

**AI Agent:**
Your order ORD-1042 has been shipped and is currently in transit. The expected delivery date is 24 October.

**Another scenario – Tracking API unavailable**

**Customer:**
Can you check my order ORD-1044?

**AI Agent:**
I could retrieve your order details, but shipment tracking is temporarily unavailable. I can't confirm your delivery date yet.

The agent must not invent delivery dates or provide unsupported information.

## 🔍 Agent Evaluation Framework

A key objective of this project is to measure how reliably the agent performs.

The following evaluation dimensions are considered:

| Evaluation Metric | What It Measures |
|---|---|
| Tool Reliability | Whether tools execute successfully |
| Tool Selection | Whether the correct tool is selected |
| Functional Correctness | Whether the returned order and delivery information is correct |
| Failure Handling | Whether the agent handles API failures safely |
| Task Success Rate | Percentage of customer requests completed correctly |
| Response Latency | Time taken to generate the final response |
| Token Usage | Number of tokens consumed |
| Efficiency | Whether unnecessary model calls and tool executions can be reduced |

## 📈 Observability with Langfuse

Langfuse is used to monitor and trace agent execution.

The observability layer helps inspect:

- LLM calls and model responses.
- Tool execution and tool failures.
- Agent workflow execution.
- Errors and exceptions.
- Response latency.
- Token consumption.
- Evaluation scores.

This helps identify bottlenecks and understand why an agent may fail to complete a task.

## ⚙️ Reliability Engineering

One important failure scenario is when the shipment tracking API times out.

A poorly designed agent might retry repeatedly and eventually invent an expected delivery date.

The recommended approach includes:

1. Implement bounded retry policies.
2. Validate tool responses before using them.
3. Avoid generating unsupported information.
4. Return a safe fallback response.
5. Escalate unresolved cases to human support.
6. Capture failures in Langfuse traces.

## 🧪 Hands-on Performance Optimization

The project follows three phases:

**Phase 1 – Establish Baseline**

- Run 20–30 predefined customer requests.
- Record task completion.
- Measure tool errors and response correctness.
- Capture latency and token usage.

**Phase 2 – Diagnose and Improve**

- Inspect Langfuse traces.
- Identify failed tool calls.
- Identify unnecessary LLM invocations.
- Implement bounded retries or better response validation.

**Phase 3 – Regression Testing**

- Rerun the same test dataset.
- Compare the results against the baseline.
- Verify that improvements do not break previously working scenarios.

## 🎯 Example Service Level Objectives (SLOs)

The following are illustrative targets, not measured project results.

| Metric | Target |
|---|---|
| Correct Task Completion | At least 95% |
| Tool Execution Success | At least 99% |
| P95 Response Latency | Under 5 seconds |
| Factual Correctness | At least 98% |

## 🚀 Learning Outcomes

Through this project, the following Agentic AI engineering concepts are explored:

- Building LLM-powered agents.
- Designing tool-calling workflows.
- Orchestrating agent workflows using LangGraph.
- Implementing error handling and retry mechanisms.
- Preventing hallucinations through response validation.
- Monitoring agent execution using Langfuse.
- Evaluating agent performance and reliability.
- Optimizing latency and token consumption.
- Implementing regression testing for AI agents.

## 👩‍💻 About This Project

This is an independent AI engineering project focused on exploring practical Agentic AI architectures and engineering principles.

**Focus Areas:** Generative AI | Agentic AI | LLM Observability | AI Evaluation | Reliability Engineering

**Author:** Shefali Arora

**Areas of Interest:** Cloud Computing, Generative AI, Agentic AI, AWS, AI Engineering and Technical Mentoring.

---

⭐ If you find this project useful, feel free to explore, fork, and experiment with the implementation.

