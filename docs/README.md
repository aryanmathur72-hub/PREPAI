# PrepAI Documentation

PrepAI is a full-stack interview-preparation platform with a React frontend and
a FastAPI backend. The application supports voice interview practice, resume
analysis, and AI-generated career assets.

## Project areas

- [`frontend/`](../frontend/) contains the React application.
- [`backend/`](../backend/) contains the FastAPI services and integrations.

## Setup

For prerequisites, environment variables, and instructions to run the frontend
and backend locally, see the [project README](../README.md#getting-started).

## Main integrations

The application uses Groq for transcription and language-model inference,
Cohere for embeddings, PostgreSQL with `pgvector` for semantic search, Redis
for caching, and Cloudinary for resume file storage. Configure credentials
locally as described in the project README; do not commit secrets.
