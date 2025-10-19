# Session 3 – Agents for Amazon Bedrock and Amazon Bedrock Flows

Overview: In this lab, you will create an Agent in Amazon Bedrock (no code) and build a simple Flow that chains steps like prompt, knowledge retrieval, and an optional API call. You will test the Agent in the console and deploy the Flow.

Estimated time: 2–3 hours
Region: us-east-1 (N. Virginia)

## Learning Objectives

- Understand what Amazon Bedrock Agents are and how they automate tasks with foundation models.
- Create and test an Agent with instructions and optional tools.
- Connect a Knowledge Base to ground answers in your own documents.
- Build a Bedrock Flow that orchestrates multiple steps.
- Deploy and test the Flow end-to-end.

## Prerequisites

- AWS account with permissions for Bedrock, S3, and (optional) OpenAPI tools.
- Bedrock model access enabled (e.g., Claude 3 Sonnet; Titan Embeddings if using Knowledge Bases).
- A Knowledge Base from Session 2 (recommended), or sample docs in S3.

💡 Tip: Keep two browser tabs open: one for Bedrock Agents, one for Bedrock Flows.

---

## Step-by-Step Guide

### 1. Open Amazon Bedrock in the AWS Console

1. Sign in to the AWS Console.
2. Search for "Amazon Bedrock" and open it.

✅ You should now see the Amazon Bedrock console.

![Open Bedrock](images/open-bedrock.png)

### 2. Create a new Agent (no code)

1. In the left menu, click "Agents" → "Create agent".
2. Name: `demo-support-agent`.
3. Foundation model: select a chat-capable model (e.g., Claude 3 Sonnet).
4. Instructions: describe your agent’s purpose in simple language (e.g., "You are a helpful support assistant for our docs.").
5. Click "Create".

✅ You should now see your agent details page.

![Create Agent Console Step](images/create-agent.png)

### 3. Add knowledge and (optional) an action group

1. In the agent page, find "Knowledge" and click "Add knowledge base".
2. Select the Knowledge Base created in Session 2 (or create one now).
3. Save changes.
4. (Optional) Add an Action group:
   - Click "Add action group".
   - Provide an OpenAPI schema (YAML/JSON) for your API, or skip this if you don't have one.
   - Map API operations to natural-language intents if prompted.
   - Save the action group.

✅ You should now see the knowledge base attached. If added, your action group appears in the list.

![Attach KB](images/attach-kb.png)

### 4. Test the Agent using the Chat Playground

1. Click "Test" or "Open chat" on the agent page.
2. Ask a grounded question your docs can answer (e.g., "Summarize our onboarding policy.").
3. Check the response for citations. If you added actions, try a query that triggers a tool.
4. Use the trace/observability view (if available) to see retrieval steps.

✅ You should now see grounded answers and, if applicable, tool calls with results.

![Agent Chat Test](images/agent-chat.png)

### 5. Create a simple Flow (prompt → retrieve → answer → optional API)

1. In the left menu, click "Flows" → "Create flow".
2. Flow name: `demo-support-flow`.
3. Add nodes:
   - Input node (user query).
   - Retrieve node (select your Knowledge Base).
   - Prompt/LLM node (Give system instructions like "Answer using only retrieved context. Cite sources.").
   - (Optional) Tool/API node (connect to a tool defined by an OpenAPI spec or an existing integration).
   - Output node (final answer).
4. Connect the nodes: Input → Retrieve → LLM → (Optional Tool) → Output.
5. Save the flow.

✅ You should now see a connected graph with nodes and edges.

![Create Flow](images/create-flow.png)

### 6. Deploy and test the Flow

1. Click "Activate" or "Deploy" (button label may vary).
2. Open the built-in test console for the flow.
3. Enter a test query (e.g., "List key points from the onboarding guide and cite sources.").
4. Review the output and check the citations.

✅ You should now see a final answer produced by the Flow with citations.

![Test Flow](images/test-flow.png)

### 7. Iterate and improve

1. If answers are weak, update the Prompt node with stricter instructions.
2. Adjust retrieval settings in the Knowledge Base (chunk size, overlap, top-k) and re-ingest.
3. Re-test the Flow.

✅ You should now observe improved, more grounded answers.

![Improve Flow](images/improve-flow.png)

---

## Verify Results

- Agent responds with grounded answers and shows citations.
- Flow runs end-to-end and returns a single final answer.
- Optional tool calls succeed (if you added an action group).

---

## Cleanup

1. In Bedrock → Agents, delete the `demo-support-agent` if no longer needed.
2. In Bedrock → Flows, deactivate and delete `demo-support-flow` if not needed.
3. Keep or delete your Knowledge Base depending on future use.

⚠️ Note: Deleting the flow and agent prevents ongoing costs.

---

## Further Reading

- Official workshop for Agents, Guardrails & Flows (concepts and hands-on):
  - https://catalog.us-east-1.prod.workshops.aws/workshops/1e5b6626-f63c-41d7-adcb-4a3cdfd279ac/en-US
