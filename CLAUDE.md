# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

A local interview-practice tool for AI/LLM engineering interview questions, plus the question bank it serves. The `md/` directory is the **source data** (do not edit it as part of app work). `backend/` and `frontend/` are currently empty — the app is still at the design stage.

Design document (read this before implementing): `docs/superpowers/specs/2026-12-21-interview-practice-app-design.md`. Its status line says whether it has been approved.

Not a git repository.

## Question bank format (`md/`)

15 files, 280 questions total. Two distinct formats — parsers must handle both:

- `01`–`09` "合并题库" files (180 questions): each question starts with `## Qxx · 题干`; contains `**标准答案（可直接口述）**`, `**大白话理解**`, `**理解性回答**`, `**速记要点**` sections, plus metadata lines `- **相似问法**`, `- **所属模块**`, `- **合并来源**`.
- `模拟面试01`–`05` files (100 questions): each question starts with `### 第 N 题 · 题干`; contains `**口述答案**` and `- **可能追问**`.
- `00-面试题总结与学习路线.md` is a roadmap, not a question file: no question cards, rendered as a plain reference tab.
- Question numbers are only unique within a file (mock-interview files each restart at 第 1 题), so question IDs must include the file prefix.
- Follow-up ideas are also scattered as prose inside merged-bank answers under labels like `常见追问` / `高频追问` / `追问点`; these count toward the dedup corpus.

## Intended architecture (from the design doc)

- Frontend: React 18 + Vite + TypeScript, plain CSS, `react-markdown`; one tab per md file; each question card has a textarea and submit button; results kept in localStorage.
- Backend: FastAPI, parses `md/` at startup, exposes `/api/files`, `/api/files/{id}`, `/api/grade`. `/api/grade` makes a single OpenAI-compatible call to Volcengine Ark (`ARK_BASE_URL`, `ARK_MODEL`, `ARK_API_KEY` in `backend/.env`) returning strict JSON: score 0–100, three dimension comments, improvements, and exactly three follow-up questions.
- Follow-up dedup: prompt-level exclusion plus server-side similarity check (`difflib` ≥ 0.75 or containment) against the full dedup corpus; regenerate once on collision, mark `flagged` if still duplicate.
- The API key must never reach the frontend, responses, or localStorage.

Intended commands once implemented:

```bash
# backend
cd backend && uvicorn app.main:app --reload --port 8000
cd backend && pytest                                   # all tests
cd backend && pytest tests/test_parser.py::test_name   # single test

# frontend (proxies /api to 127.0.0.1:8000)
cd frontend && npm run dev
cd frontend && npm run build
```

## Language

UI text, prompts, error messages, and documentation are written in Chinese.
