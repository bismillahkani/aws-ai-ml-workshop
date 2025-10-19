# AWS AI & ML Hands-on Workshop (2 Days)

Welcome! This repo contains a 2-day, hands-on workshop for beginners. You will:

- Build an end-to-end ML workflow with Amazon SageMaker Canvas.
- Create a Retrieval Augmented Generation (RAG) chatbot using Amazon Bedrock Knowledge Bases.

Style: short steps, simple words, many clicks. Use region us-east-1 (N. Virginia) unless told otherwise.

## Schedule

- Day 1 Morning – Session 1: End-to-end Machine Learning using SageMaker Canvas
- Day 1 Afternoon – Session 2: AWS Bedrock Knowledge Base and RAG (Console Experience)
- Day 2 Morning – Session 3: Agents for Amazon Bedrock and Amazon Bedrock Flows
- Day 2 Afternoon – Session 4: Guardrails for Amazon Bedrock and Multi-Agent Collaboration

## Prerequisites

- AWS account with required permissions (AdministratorAccess is easiest for workshops). If using fine-grained access, include at least:
  - AmazonSageMakerFullAccess
  - AmazonBedrockFullAccess
  - AmazonS3FullAccess
  - AmazonOpenSearchServiceFullAccess (for the vector store)
- Region: us-east-1 (N. Virginia)
- Web browser: Latest Chrome or Edge
- Amazon Bedrock model access in the chosen region:
  - Embeddings: Titan Embeddings G1 – Text
  - Chat model: Claude 3 Sonnet (or Amazon Titan Text G1 – Lite)
  - In the console: Amazon Bedrock → Model access → Enable these models
- Optional: Set a cost budget and alerts in AWS Billing

## Workshop Folders

- Session 1: End-to-end Machine Learning using SageMaker Canvas → [Session1/README.md](Session1/README.md)
- Session 2: Bedrock Knowledge Base & RAG (Console) → [Session2/README.md](Session2/README.md)
- Session 3: Agents & Flows → [Session3/README.md](Session3/README.md)
- Session 4: Guardrails & Multi-Agent → [Session4/README.md](Session4/README.md)

## Cleanup Reminder

Each session includes Cleanup steps. Please run them to avoid ongoing charges.
