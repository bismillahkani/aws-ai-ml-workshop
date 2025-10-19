# Session 2 – AWS Bedrock Knowledge Base and RAG (Console Experience)

Objective: Build a practical Retrieval Augmented Generation (RAG) chatbot using Amazon Bedrock Knowledge Bases. You will upload documents to Amazon S3, index them with embeddings, connect a vector store, and ask grounded questions with a chat model.

Estimated time: 2.5–3 hours
Region: us-east-1 (N. Virginia)

## Architecture (what you will build)

- You store documents in Amazon S3.
- Amazon Bedrock Knowledge Base ingests and chunks your documents.
- Embeddings model creates vector representations.
- Vectors are stored in an Amazon OpenSearch Serverless collection.
- A chat model (e.g., Claude 3 Sonnet) answers questions using retrieved passages.

![RAG Architecture](./images/architecture.png)

## What you will do

1. Enable Bedrock model access
2. Prepare an S3 bucket and upload documents
3. Create a Bedrock Knowledge Base
4. Configure embeddings and the vector store (OpenSearch Serverless)
5. Ingest (sync) and index your documents
6. Test questions in the console (RAG chat)
7. Tune retrieval (chunking, top-k, filters)
8. Add prompt patterns for better grounding
9. Optional: Connect an Agent
10. Cleanup

## Prerequisites

- IAM permissions for Bedrock, S3, and OpenSearch Serverless
- Bedrock model access granted:
  - Embeddings: Titan Embeddings G1 – Text
  - Chat: Claude 3 Sonnet (or Titan Text G1 – Lite)

## Part A – Enable Bedrock model access

1. Open Amazon Bedrock in the AWS console.
2. In the left menu, click "Model access".
3. Enable access for:
   - "Titan Embeddings G1 – Text".
   - "Claude 3 Sonnet" (or "Titan Text G1 – Lite").
4. Wait until status shows "Access granted".

Checkpoint: You should now see the selected models as Enabled.

![Model Access](./images/bedrock-model-access.png)

## Part B – Prepare documents in Amazon S3

1. Open Amazon S3 → Click "Create bucket".
2. Name: a unique name (e.g., `kb-rag-<initials>-<random>`).
3. Region: us-east-1.
4. Click "Create bucket".
5. Open your bucket → Click "Create folder" → name `docs/`.
6. Click "Upload" and add a few files (PDF, TXT, MD, HTML). Use content you can share safely.

Checkpoint: You should now see your files under the `docs/` prefix.

![S3 Documents](./images/s3-docs.png)

## Part C – Create the Knowledge Base

1. Go to Amazon Bedrock → "Knowledge bases" → "Create knowledge base".
2. Name: `kb-rag-demo`.
3. IAM role: Create a new role when prompted (allow S3 and OpenSearch access).
4. Data source: Choose "S3" and select your bucket and `docs/` folder.
5. Embeddings model: Select "Titan Embeddings G1 – Text".
6. Vector store: Choose "Amazon OpenSearch Serverless".
7. If you don't have a collection:
   - Click "Create new collection".
   - Collection type: "Vector search".
   - Name: `kb-rag-collection`.
   - Create the collection (it can take a few minutes).
8. Click "Create knowledge base".

Checkpoint: You should now be on the knowledge base details page.

![KB Created](./images/kb-created.png)

## Part D – Ingest (sync) and index documents

1. On the knowledge base page, click "Sync" or "Ingest".
2. Wait for the job to complete. Refresh if needed.
3. Confirm documents count and tokens processed.

Checkpoint: You should now see a successful sync with documents indexed.

![KB Synced](./images/kb-synced.png)

## Part E – Test your RAG in the console

1. On the knowledge base page, click "Test" or "Ask".
2. Select chat model: "Claude 3 Sonnet" (or Titan Text Lite).
3. Ask a question your docs can answer, for example:
   - "Summarize the key points from our onboarding guide."
   - "What are the support hours described in these docs?"
   - "Cite sources in your answer."
4. Review the answer and the citations panel.

Checkpoint: You should now see an answer grounded by retrieved passages with citations.

![KB Chat](./images/kb-chat.png)

## Part F – Tune retrieval for better answers

1. Open your knowledge base settings → Data source → Advanced (if available).
2. Chunking strategy:
   - Start with default. If answers lack context, try Fixed-size chunking.
   - Chunk size: 500–1,000 tokens. Overlap: 50–150 tokens.
3. Retrieval parameters:
   - Top-k: 3–5 is a good start. Increase to 7–10 if context is sparse.
   - Similarity threshold: Raise it to reduce off-topic passages.
4. Re-run "Sync" after changing chunking to re-index.
5. Test the same questions again and compare quality.

Checkpoint: You should now see more focused answers with relevant citations.

![Retrieval Tuning](./images/retrieval-tuning.png)

## Part G – Prompt patterns (copy/paste)

Use these in the Test panel to improve grounding and citations.

- Grounded answer with citations:
  "Answer using only the provided sources. If the answer is not in the sources, reply: 'I don't know based on the current documents.' Cite the document titles or links."

- Focused summary:
  "Summarize the attached passages into 3 bullet points. Include exact phrases when relevant and cite the source for each bullet."

- Extract key facts:
  "From the provided passages, extract the policy name, contact email, and response time. If any item is missing, state 'Not found in sources'."

- Safety/Scope:
  "If a question is outside the provided documents, politely refuse and say which topics are covered instead."

Checkpoint: You should now see answers that follow your instructions and cite sources.

![Prompting](./images/prompting.png)

## Part H – Optional: Connect an Agent (preview/optional)

1. Go to Bedrock → "Agents" → "Create agent".
2. Name your agent and select a chat model.
3. Under Knowledge, connect the knowledge base you created.
4. Save and test the agent in the built-in test console.

## Part I – Quality checks and evaluation (quick loop)

1. Prepare 5–10 test questions with expected answers.
2. Ask each question in the Test panel.
3. Check for:
   - Is the answer correct and grounded?
   - Are citations present and relevant?
   - Are hallucinations minimized?
4. Adjust chunking, top-k, and prompts; test again.

## Cost controls

- Use small document sets during testing.
- Keep the OpenSearch Serverless collection only while needed.
- Disable long-running ingestion jobs.
- Delete unused knowledge bases and S3 test data after the lab.

## Cleanup

1. In Bedrock, delete the Knowledge Base if you no longer need it.
2. Delete the OpenSearch Serverless collection used for vectors.
3. In S3, delete the uploaded documents and the test bucket if not needed.

## Troubleshooting

- Model access pending: Wait a few minutes and refresh the page.
- Ingestion failed: Check S3 path, file formats, and the IAM role permissions.
- No citations: Raise top-k or adjust chunk size/overlap; ensure documents truly contain the answer.
- Off-topic answers: Increase similarity threshold; add a strict grounding prompt.

## FAQ

- Will this use only my documents?
  - Yes, when grounded through the knowledge base. Add a prompt that forbids outside knowledge.
- Which file types work best?
  - Clean text (TXT/MD/HTML/PDF). Avoid scanned PDFs without text.
- Can I use other vector stores?
  - Knowledge Bases supports multiple options. This lab uses OpenSearch Serverless for simplicity.

## References

- This workshop content is inspired by the flow demonstrated in the following video (reinterpreted and rewritten for a hands-on lab):
  - [YouTube video](https://www.youtube.com/watch?v=It769ydwS-k)
