# AI Engineering Mistral Portfolio Exercise

This repository is the **launcher** for a full-stack AI engineering exercise. The actual starter project lives in `ai-engineering-mistral-project/`.

## What This Repo Contains
- A production-style starter system (frontend + backend + tests).
- A missing model integration that students must complete.
- A deployment requirement: tests hit a **public** `/generate` endpoint.

## What Students Must Do
- Integrate a **quantized Mistral 7B** runtime.
- Preserve the `/generate` API contract.
- Deploy the backend on a **free-tier** hosting provider.
- Pass tests that call the **deployed** endpoint.
- Present engineering decisions and tradeoffs.

## Start Here
- Detailed instructions: `ai-engineering-mistral-project/README.md`
- Architecture: `ai-engineering-mistral-project/docs/architecture.md`
- Assignment overview: `ai-engineering-mistral-project/docs/assignment_overview.md`
- Integration checklist: `ai-engineering-mistral-project/docs/integration_checklist.md`
- Deployment requirements: `ai-engineering-mistral-project/docs/deployment_requirements.md`

## Quick Start (High-Level)
1. `cd ai-engineering-mistral-project`
2. Install backend dependencies from `backend/requirements.txt`.
3. Implement the model loader and configure `configs/model_config.py`.
4. Deploy the backend and export `DEPLOYED_API_URL`.
5. Run `./scripts/run_tests.sh`.

If you are looking for the full exercise specification, open `ai-engineering-mistral-project/README.md`.
