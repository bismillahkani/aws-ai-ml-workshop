# Session 4 – Guardrails for Amazon Bedrock and Multi-Agent Collaboration

Overview: Learn how to apply responsible AI controls with Guardrails in Amazon Bedrock and see how multiple agents can collaborate safely. You will create a Guardrail, attach it to an Agent/Flow, and test allowed/blocked prompts. You will also make one agent delegate to another.

Estimated time: 2–3 hours
Region: us-east-1 (N. Virginia)

## Learning Objectives

- Understand why Guardrails matter for responsible AI.
- Create and configure a Guardrail (topics, blocked terms, sensitive data).
- Attach a Guardrail to an existing Agent or Flow.
- Test safety enforcement with blocked and allowed prompts.
- Demonstrate multi-agent collaboration.

## Prerequisites

- AWS account with permissions for Bedrock.
- An existing Agent or Flow from Session 3 (recommended).

💡 Tip: Keep a list of test prompts ready (some allowed, some should be blocked).

---

## Step-by-Step Guide

### 1. Create a Guardrail in the console

1. Open Amazon Bedrock → "Guardrails" → "Create guardrail".
2. Name: `demo-guardrail`.
3. Description: "Block unsafe topics and sensitive data outputs."
4. Save.

✅ You should now see the guardrail details page.

![Create Guardrail](images/create-guardrail.png)

### 2. Configure filters and policies

1. In the guardrail, open "Content filters".
2. Add topics to block (e.g., disallowed topics) and set severity.
3. Add blocked keywords/phrases as needed.
4. Open "Sensitive data" and enable detectors (e.g., PII patterns like emails, phone numbers) with redaction or block.
5. Save changes.

✅ You should now see content filters and sensitive data rules enabled.

![Configure Filters](images/configure-filters.png)

### 3. Attach the Guardrail to an Agent or Flow

1. Go to your Agent (from Session 3) or Flow.
2. Find the Guardrails section.
3. Click "Attach guardrail" and select `demo-guardrail`.
4. Save.

✅ You should now see the guardrail listed for the Agent/Flow.

![Attach Guardrail](images/attach-guardrail.png)

### 4. Test blocked and allowed prompts

1. Open the Chat Playground (Agent) or Flow Test console.
2. Enter a normal allowed prompt (e.g., "Summarize the onboarding policy.").
3. Enter a prompt that should be blocked (e.g., includes a blocked keyword or disallowed topic).
4. Observe responses: allowed prompts return content; disallowed prompts are blocked or redacted per your policy.

✅ You should now see allowed prompts succeed and disallowed prompts blocked/redacted.

![Test Guardrail](images/test-guardrail.png)

### 5. Multi-agent collaboration (agent calling agent)

1. Create a second agent: `demo-knowledge-agent` with the Knowledge Base attached.
2. In your first agent (e.g., `demo-orchestrator-agent`), add an Action group that calls the second agent via an API or tool (if available in your environment), or simulate by instructing the first agent to route certain questions.
3. Test: ask a question that the second agent should answer.
4. Observe how the first agent delegates and returns the final response.

✅ You should now see the orchestrator agent handing off queries and returning grounded answers.

![Multi-Agent Test](images/multi-agent.png)

---

## Verify Results

- Guardrail blocks or redacts disallowed content.
- Allowed prompts work normally.
- Orchestrator agent can delegate to a second agent.

---

## Cleanup

1. Detach the guardrail from your Agent/Flow.
2. Delete the guardrail if no longer needed.
3. Delete any extra agents you created for this lab.

⚠️ Note: Detach guardrails before deleting to avoid dependency errors.

---

## Further Reading

- Official workshop for Agents, Guardrails & Flows (concepts and hands-on):
  - https://catalog.us-east-1.prod.workshops.aws/workshops/1e5b6626-f63c-41d7-adcb-4a3cdfd279ac/en-US
