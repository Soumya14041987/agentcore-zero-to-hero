# Day 01: AWS AgentCore Explained, AI Agent to Production in 8 Minutes

▶️ **Video:** https://youtu.be/ieRUaqM9oGs

![Day 01 thumbnail](https://i.ytimg.com/vi/ieRUaqM9oGs/maxresdefault.jpg)

**Running example:** an order support agent for an online store. It answers customers, checks orders and issues refunds. We follow this one agent from a laptop prototype to production.

---

## 1. What is Amazon Bedrock AgentCore?

**Q: What is it, in one line?**
A set of managed AWS services for running AI agents securely and at scale, without building the plumbing yourself.

**Q: Do I have to use a specific framework or model?**
No. It works with any framework (Strands Agents, LangGraph, CrewAI, LlamaIndex and others) and any model, inside or outside Amazon Bedrock.

**Q: When did it become generally available?**
October 2025 (AWS What's New, 13 Oct 2025).

**Q: How many parts does it have?**
AWS lists 13 parts on the overview page (as of 19 Dec 2026; the count can change). Each part works on its own or together. Treat them as building blocks, not a framework you adopt all at once.

---

## 2. Why do agents stall before production?

**Q: What changes between my laptop and production?**
On a laptop, an agent is one Python file and a model call. In production, five questions show up:

| # | Question | AgentCore answer |
|---|---|---|
| 1 | Where does it run? | 🏗️ Runtime |
| 2 | What does it remember? | 🧠 Memory |
| 3 | How does it reach my systems? | 🔌 Gateway |
| 4 | Who is it acting for? | 🔐 Identity |
| 5 | How do I see what it did? | 📊 Observability |

Most agent projects stall here, not because the model is weak but because the infrastructure around it is a project of its own.

---

## 3. AgentCore Runtime: where does it run?

**Q: What is Runtime?**
A serverless home for your agent. You bring agent code in any framework; Runtime hosts it and scales it up and down with traffic.

**Q: How do I deploy code to it?**
Upload your code or bring a container image.

**Q: How are users kept apart?**
Every user session runs in its own isolated microVM, so one customer's conversation stays separate from every other session.

**Q: How long can a session run, and which protocols does it speak?**
Up to 8 hours (on the microVM compute type). Runtime supports MCP and the Agent-to-Agent protocol (A2A).

---

## 4. AgentCore Memory: what does it remember?

**Q: What is short-term memory?**
The turns of the current conversation, so the customer doesn't repeat their order number in every message.

**Q: What is long-term memory?**
Memory that persists across sessions. Built-in strategies extract facts and preferences (for example, "this customer prefers email updates").

**Q: Do I run a database for it?**
No. You control what gets remembered; AgentCore stores it.

---

## 5. AgentCore Gateway: how does it reach my systems?

**Q: What does Gateway do?**
It turns existing APIs, Lambda functions and services into MCP tools that any agent can call.

**Q: What can I point it at?**
An OpenAPI spec, a Smithy model, a Lambda function or an existing MCP server. Your order API becomes a tool like `get_order` with a few lines of configuration.

**Q: Why MCP?**
One Gateway endpoint serves many tools, and because they are standard MCP tools they work with any agent that speaks MCP, not only the one you built today.

---

## 6. AgentCore Identity: who is the agent acting for?

**Q: How does inbound access work?**
With IAM or your existing identity provider, such as Amazon Cognito, Okta, Microsoft Entra ID or Auth0.

**Q: How does outbound access work?**
Identity handles OAuth flows and keeps tokens and API keys in a secure token vault, so the agent has no hard-coded secrets.

**Q: What does that mean for the support agent?**
When it issues a refund, it does so as the signed-in customer, with only the access it was given.

---

## 7. AgentCore Observability: how do I see what it did?

**Q: Where do I see traces?**
Every request produces traces you can open in Amazon CloudWatch, with dashboards for latency, token usage and errors.

**Q: What is in a trace?**
Each model call, each tool call and how long each step took, in one timeline.

**Q: Can I use my own tools?**
Yes. Telemetry is OpenTelemetry compatible, so you can send it to the observability tools you already use. When a refund fails, you can follow the exact step that broke.

---

## 8. Control: Policy, Evaluations and built-in tools

**Q: What is AgentCore Policy?**
It checks every tool call before it runs, using rules compatible with Cedar, AWS's open source policy language. Example: refunds over a set amount are blocked, every time. (Policy GA: March 2026.)

**Q: What is AgentCore Evaluations?**
It scores your agent's sessions and traces, so you can test quality before a release.

**Q: Which built-in tools are there?**
- 🧮 **Code Interpreter**: runs Python, JavaScript or TypeScript in a sandbox
- 🌐 **Browser**: lets an agent work with real web pages

---

## 9. Harness vs Runtime: which one do I pick?

| | AgentCore Harness | AgentCore Runtime |
|---|---|---|
| What it is | A managed agent loop | Hosting for a loop you own |
| You provide | Model, prompt, tools and memory as configuration | Your own framework, graph or workflow code |
| Best for | Speed | Control, custom patterns, bidirectional streaming |

**Rule of thumb:** start with Harness for speed, choose Runtime for control.

---

## 10. Getting started with the AgentCore CLI

**Q: What do I need first?**
Node.js, Python and AWS credentials configured on your machine.

**Q: What are the commands?**

```bash
# 1. Install the AgentCore CLI from npm
npm install -g @aws/agentcore

# 2. Create a project from the Strands Agents (Python) template
agentcore create --name MyProject --template agent-python-strands

# 3. Run and test the agent locally
agentcore dev

# 4. Deploy to AgentCore Runtime (the first deploy takes a few minutes while it sets up your account)
agentcore deploy

# 5. Invoke the deployed agent
agentcore invoke --runtime agent --payload '{"prompt":"Hello"}'
```

> ⚠️ These commands come from AWS's [Get started with the AgentCore CLI](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agentcore-get-started-cli.html) guide. They were not run for this episode, so check that page for the current flags and prerequisites before you run them.

**Q: What do I get at the end?**
An agent running in AgentCore Runtime, with Memory attached.

---

## 11. One request, end to end

**Q: What happens when a customer asks "Where is my refund?"**

```
Customer ─▶ 🔐 Identity ─▶ 🏗️ Runtime ─▶ 🧠 Memory ─▶ 🔌 Gateway ─▶ 🛡️ Policy
                                                                       │
                              📊 Observability records every step ◀────┘
```

1. **Identity** checks who the customer is.
2. **Runtime** starts their isolated session.
3. **Memory** recalls their last order.
4. **Gateway** calls the order API as a tool.
5. **Policy** approves the action.
6. **Observability** records every step, so you can prove what happened.

---

## 12. Recap and pricing

**Q: The core five in one line each?**
- 🏗️ Runtime runs it
- 🧠 Memory remembers
- 🔌 Gateway connects tools
- 🔐 Identity controls access
- 📊 Observability shows you everything

**Q: The one thing to remember?**
AgentCore doesn't replace your agent framework. It gives your agent a production home.

**Q: How is it priced?**
Consumption based, with no upfront commitment, and you pay for CPU only while your agent is actively working. Check the [AgentCore pricing page](https://aws.amazon.com/bedrock/agentcore/pricing/) for your region. Exact prices, quotas and region counts are left out on purpose because they change.

---

## 📚 Official AWS sources (read 17 to 19 Dec 2026)

- [What is Amazon Bedrock AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html)
- [AgentCore FAQs](https://aws.amazon.com/bedrock/agentcore/faqs/)
- [Amazon Bedrock AgentCore is now generally available (13 Oct 2025)](https://aws.amazon.com/about-aws/whats-new/2025/10/amazon-bedrock-agentcore-available/)
- [Policy in Amazon Bedrock AgentCore is now generally available (March 2026)](https://aws.amazon.com/about-aws/whats-new/2026/03/policy-amazon-bedrock-agentcore-generally-available/)
- [AgentCore harness vs. Runtime](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/harness-vs-runtime.html)
- [Get started with the AgentCore CLI](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agentcore-get-started-cli.html)
- [AgentCore release notes](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/release-notes.html)

## ⏭️ Next

The rest of the series builds each part hands-on. Day 02 adds the next folder here.

⬅️ [Back to all episodes](../README.md)
